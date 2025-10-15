# Code Efficiency Report - Claudable

**Date:** 2025-10-15  
**Analysis Scope:** Full codebase review across Python backend and TypeScript frontend

## Executive Summary

After analyzing the Claudable codebase, I identified several areas where code efficiency could be improved. This report documents the most impactful inefficiencies found and provides recommendations for optimization.

---

## Identified Inefficiencies

### 1. **Duplicate Database Queries in CLI Session Manager** ⭐ **SELECTED FOR FIX**
**File:** `apps/api/app/services/cli_session_manager.py`  
**Lines:** 18-43, 45-74, 76-85

**Issue:**  
The `CLISessionManager` class fetches the same `Project` object from the database multiple times in different methods, even though caching is implemented. The cache is checked but then the database is still queried immediately afterward in every method.

**Impact:**
- Unnecessary database load
- Slower API response times
- Redundant code that could be consolidated

**Example:**
```python
def get_session_id(self, project_id: str, cli_type: CLIType) -> Optional[str]:
    # Check cache first
    if project_id in self._session_cache:
        cached_session = self._session_cache[project_id].get(cli_type)
        if cached_session:
            return cached_session
    
    # Get from database - happens even when cache exists!
    project = self.db.get(Project, project_id)
    # ...
```

**Recommendation:**  
Only query the database when the cache miss occurs. Also, the `get_all_sessions` method doesn't use the cache at all.

---

### 2. **Inefficient Process Log Storage**
**File:** `apps/api/app/services/local_runtime.py`  
**Lines:** 114-130

**Issue:**  
The process log storage appends to a list for every single line of output and checks for duplicates by comparing with the last item. For long-running processes, this list grows to 1000 items and performs O(1) checks on every line but keeps all 1000 lines in memory permanently.

**Impact:**
- Memory usage grows with each project
- Log data persists in memory even after process stops (line 496-497 cleans it, but only on explicit stop)
- Multiple string operations per line for duplicate detection

**Example:**
```python
# Current approach
if _process_logs[project_id] and _process_logs[project_id][-1] == stripped_line:
    return
    
_process_logs[project_id].append(stripped_line)
if len(_process_logs[project_id]) > 1000:
    _process_logs[project_id] = _process_logs[project_id][-1000:]
```

**Recommendation:**  
Use a circular buffer (deque with maxlen) which is more efficient and automatically handles size limits without manual slicing.

---

### 3. **Repeated File Hashing in Dependency Installation**
**File:** `apps/api/app/services/local_runtime.py`  
**Lines:** 246-314

**Issue:**  
The `_should_install_dependencies` and `_save_install_hash` functions both read and hash the same files (`package.json`, `package-lock.json`) independently. This means files are read and hashed twice - once for checking and once for saving.

**Impact:**
- Double file I/O operations
- Redundant MD5 hashing computations
- Code duplication (same logic in two places)

**Example:**
```python
def _should_install_dependencies(repo_path: str) -> bool:
    # Reads and hashes files
    with open(package_json_path, 'rb') as f:
        current_hash += hashlib.md5(f.read()).hexdigest()
    # ...

def _save_install_hash(repo_path: str) -> None:
    # Reads and hashes the SAME files again!
    with open(package_json_path, 'rb') as f:
        current_hash += hashlib.md5(f.read()).hexdigest()
    # ...
```

**Recommendation:**  
Extract hash computation into a shared helper function that both methods can use.

---

### 4. **Multiple Database Sessions in List Projects**
**File:** `apps/api/app/api/projects/crud.py`  
**Lines:** 213-280

**Issue:**  
The `list_projects` endpoint performs a query to get all projects with their last messages, then loops through each project to fetch service connections in separate queries. This results in N+1 query problem.

**Impact:**
- With 10 projects, this performs 11 queries (1 for projects + 10 for service connections)
- Scales poorly as project count increases
- Higher database load and API latency

**Example:**
```python
# First query - gets all projects
projects_with_last_message = (
    db.query(ProjectModel, last_message_subquery.c.last_message_at)
    # ...
).all()

# Then loops and queries service connections for EACH project
for project, last_message_at in projects_with_last_message:
    service_connections = db.query(ProjectServiceConnection).filter(
        ProjectServiceConnection.project_id == project.id
    ).all()  # N additional queries!
```

**Recommendation:**  
Use eager loading with SQLAlchemy's `joinedload()` or fetch all service connections in a single query with an IN clause.

---

### 5. **Synchronous Event Loop Creation in Monitoring Thread**
**File:** `apps/api/app/services/local_runtime.py`  
**Lines:** 147-154, 202-209

**Issue:**  
The error monitoring function creates a new event loop for each WebSocket message sent, which is inefficient for async operations running in a thread context.

**Impact:**
- Event loop creation overhead on every error
- Potential conflicts with existing event loops
- Not following asyncio best practices

**Example:**
```python
def send_error_with_context(error_id, lines):
    # ...
    try:
        loop = asyncio.new_event_loop()  # Creates new loop every time!
        asyncio.set_event_loop(loop)
        loop.run_until_complete(
            manager.send_message(project_id, message_data)
        )
```

**Recommendation:**  
Use `asyncio.run_coroutine_threadsafe()` with a persistent event loop, or redesign to use async/await throughout.

---

### 6. **Redundant Repository Normalization**
**File:** `apps/api/app/services/local_runtime.py`  
**Lines:** 360-386

**Issue:**  
The code checks for and removes pnpm/yarn artifacts every time `start_preview_process` is called, even though this only needs to happen once per project initialization.

**Impact:**
- Unnecessary file system checks on every preview start
- Potential `shutil.rmtree` operations that could be expensive
- Multiple `os.path.exists()` calls that could be batched

**Example:**
```python
# Runs every time start_preview_process is called
try:
    pnpm_lock = os.path.join(repo_path, "pnpm-lock.yaml")
    yarn_lock = os.path.join(repo_path, "yarn.lock")
    if os.path.exists(pnpm_lock) or os.path.exists(yarn_lock):
        # Remove node_modules completely...
        shutil.rmtree(os.path.join(repo_path, "node_modules"))
```

**Recommendation:**  
Move this to project initialization phase or track whether normalization has been done.

---

### 7. **Duplicate Service Status Dictionary Creation**
**File:** `apps/api/app/api/projects/crud.py`  
**Lines:** 252-257, 430-435

**Issue:**  
The same logic for ensuring all service providers are represented in the services dictionary is duplicated in two functions.

**Impact:**
- Code duplication increases maintenance burden
- If service providers are added/removed, both locations must be updated
- Minor performance impact from repeated logic

**Example:**
```python
# In list_projects():
for provider in ["github", "supabase", "vercel"]:
    if provider not in services:
        services[provider] = {"connected": False, "status": "disconnected"}

# In update_project() - SAME CODE:
for provider in ["github", "supabase", "vercel"]:
    if provider not in services:
        services[provider] = {"connected": False, "status": "disconnected"}
```

**Recommendation:**  
Extract into a helper function that both methods can use.

---

## Priority Ranking

1. **HIGH:** Multiple Database Sessions in List Projects (#4) - Direct performance impact on API
2. **HIGH:** Duplicate Database Queries in CLI Session Manager (#1) - Affects every CLI operation
3. **MEDIUM:** Inefficient Process Log Storage (#2) - Memory concerns for long-running processes
4. **MEDIUM:** Repeated File Hashing (#3) - I/O overhead on every preview start
5. **MEDIUM:** Synchronous Event Loop Creation (#5) - Async best practices
6. **LOW:** Redundant Repository Normalization (#6) - One-time cost per process start
7. **LOW:** Duplicate Service Status Dictionary (#7) - Code quality issue

---

## Recommended Fix

For this PR, I will fix **Issue #1: Duplicate Database Queries in CLI Session Manager** because:

1. It's a clear inefficiency that impacts multiple operations
2. The fix is straightforward and safe
3. It has immediate performance benefits
4. The cache is already implemented but not being used optimally
5. It demonstrates good caching practices

The fix will ensure that when the cache has a value, we don't query the database unnecessarily, and will make the `get_all_sessions` method utilize the cache as well.
