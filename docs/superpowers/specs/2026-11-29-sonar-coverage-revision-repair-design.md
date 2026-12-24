# Sonar coverage revision

Check out the exact PR head in the secretless coverage job and use the push revision on main. Keep the protected dispatcher, scanner checkout, permissions and artifact contract. The duplicated-literal gate is cleared by the `OUTSIDE_TREE` constant already on main (#15).

## Acceptance

Verify with a non-conflicting diverged Git tree and the exact workflow checkout expression. Check the helper tests and actionlint. Observe the protected workflow and Sonar App results on the exact PR revision.
