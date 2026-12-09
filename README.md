# Security audit: celery/celery

Date: 2026-12-09 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 12 issue(s): 12 critical.

## Findings

### 1. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_chord.py` line 655

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(x)).kwargs == x.kwargs
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 2. [CRITICAL] Insecure deserialization

**CWE-502** | `celery/backends/database/__init__.py` line 308

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
return pickle.loads(payload)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 3. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 225

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
restored = pickle.loads(pickle.dumps(a1))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 4. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 229

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(a2)).id == 'uuid'
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 5. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 774

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(ts)) == ts
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 6. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 776

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(ts2)) == ts2
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 7. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 819

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(self.ts))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 8. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 1248

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
reconstructed = pickle.loads(pickle.dumps(res))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 9. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/tasks/test_result.py` line 1270

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
reconstructed = pickle.loads(pickle.dumps(res))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 10. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/utils/test_pickle.py` line 25

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
unpickled = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 11. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/utils/test_pickle.py` line 42

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
unpickled = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 12. [CRITICAL] Insecure deserialization

**CWE-502** | `t/unit/backends/test_filesystem.py` line 162

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(pickle.dumps(tb))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---
