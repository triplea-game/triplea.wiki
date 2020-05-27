## `null` handling
- Avoid returning `null` values. Prefer `Optional`.
- Avoid passing `null` values as parameters to public APIs. Prefer method overloads so the parameter does not need to be specified at all
- Avoid `Optional` parameters, prefer method overloads that omit parameters
- If `null` is unavoidable, annotate nullable values with `@Nullable`

