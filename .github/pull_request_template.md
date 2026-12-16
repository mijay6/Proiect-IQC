## Summary

<!-- What changed, why, and how was it implemented? -->

## Related PLAN.md task

<!-- Example: S2 / P1 / `feat/engine-circuit-bloch`, or link the issue. -->

- [ ] Task is identified and scoped to one module/concern.

## Testing checklist

- [ ] Added or updated tests for every behavior change.
- [ ] `pytest` passes from the repository root (backend/engine changes).
- [ ] `npm test -- --run` passes in `frontend/` (frontend changes).
- [ ] Tested relevant success, validation-error, and boundary cases.
- [ ] `quantum_engine` still has no backend/web-framework imports.
- [ ] No TypeScript files or Qiskit simulation dependency were introduced.

## API and architectural changes

- [ ] No breaking API changes.
- [ ] If breaking: `docs/api_contract.md`, schemas, examples, and frontend consumer are updated together.
- [ ] Little-Endian ordering, `np.complex128`, normalization, and snapshot semantics are preserved.
- [ ] Current Context7 documentation was checked for new or changed library APIs.

<!-- Describe breaking changes or write "None". -->

## Review focus

<!-- Tell your teammate which mathematical invariant, UI behavior, or risk needs special attention. -->
