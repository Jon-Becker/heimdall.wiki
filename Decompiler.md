# Decompiler Roadmap

Roadmaps below are submitted by module collaborators which outline known issues and improvements, and an estimate to when they will be completed.

| Task              | Description                                          | Assigned To    | Current Status   | Checklist        |
| ----------------- | ---------------------------------------------------- | -------------- | ---------------- | ---------------- |
| Feature: Logs     | Add a verbose log file for use in debugging.         | @Jon-Becker    | In Queue         | <ul><li>[ ] Complete<\li></ul>|
| Fix: Payable Detection | Fix the payable detection for functions.        | @Jon-Becker    | In Queue         | <ul><li>[ ] Complete<\li></ul>|
| Fix: Empty Functions | Functions that don't SLOAD, SSTORE, RETURN, REVERT, or INVALID will not show any decompiled logic. | @Jon-Becker    | In Progress         | <ul><li>[ ] Complete<\li></ul>|
| Improvement: Documentation | Add documentation to the entire thing | @Jon-Becker    | In Queue         | <ul><li>[ ] Complete<\li></ul>|
| Fix: Postprocessing Issues | Make sure postprocessing values are properly processed for better decompilation results | @Jon-Becker    | In Queue         | <ul><li>[ ] Complete<\li></ul>|
| Improvement: Rename Consts | Constant functions and variable getters will be renamed for readability when unresolved by 4byte.directory | @Jon-Becker    | In Queue         | <ul><li>[ ] Complete<\li></ul>|