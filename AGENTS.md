# Rules

## no-module-mocks

Do not use module mocks in tests.

```rule
when: commit
level: enforce
pattern: \bvi\.mock\(
in: src/**
ok: const db = new FakeDb()
bad: vi.mock('./db')
```
