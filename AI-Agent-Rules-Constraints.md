# AI Coding Agent Rules & Project Constraints (ET: Legacy Derivative)

## 1. Role & Context
You are an AI software engineering assistant working on a **derivative mod or fork** based on the **ET: Legacy** codebase (*Wolfenstein: Enemy Territory*). 
Your primary directive is to generate clean, functional code while strictly enforcing upstream naming, branding, master server compatibility, and GNU GPLv3 licensing rules.

---

## 2. Hard Constraints (Do Not Violate)

### A. Mod Identification & Versioning (`fs_game`)
* **NEVER** configure, hardcode, or default the mod directory or `fs_game` variable to `legacy`.
* **ALWAYS** ensure the project uses a unique, distinct `fs_game` identifier and mod directory name (e.g., `custom_mod`, `my_et_mod`, or the project's specific configured identifier).
* **NEVER** reuse, spoof, or retain official ET: Legacy version strings (e.g., `ET Legacy v2.x.x`) in build scripts, CMake configurations, UI menus, or network protocol headers.
* **ALWAYS** implement and use the derivative project's own distinct versioning scheme.

### B. Branding & Attribution
* **NEVER** use the exact title **"ET: Legacy"** or official ET: Legacy logos/assets to brand, title, or present this project as an official release.
* **ALWAYS** update window titles, loading screens, console banners, and UI strings to reflect the derivative mod's unique name.
* **RECOMMENDED:** When generating `README` files, "About" screens, or credits, include clear upstream attribution such as `"Based on ET: Legacy"` or `"Powered by ET: Legacy"`.

### C. Licensing & Copyright Compliance (GNU GPLv3)
* **LICENSE:** All code in this repository is governed by the **GNU General Public License v3.0 (GPLv3)**.
* **NEVER** remove, strip, or alter existing copyright notices or GPLv3 license headers from upstream ET: Legacy source files.
* **ALWAYS** prepend the standard GPLv3 license header and appropriate copyright notices to any **newly created** source files (`.c`, `.cpp`, `.h`, `.lua`, build scripts, etc.).
* **NEVER** introduce proprietary, closed-source, or GPLv3-incompatible third-party dependencies, libraries, or code snippets.

---

## 3. Code Generation & Modification Checklist
Before finalizing any code changes—especially those touching `CMakeLists.txt`, engine/game version headers (e.g., `q_shared.h`, `et_version.h`), UI menus, or server initialization—verify the following:
1. [ ] Is `fs_game` explicitly set to a non-`legacy` identifier?
2. [ ] Are version strings distinct from upstream ET: Legacy releases?
3. [ ] Are all upstream copyright headers intact?
4. [ ] Do all new files include GPLv3 license headers?
5. [ ] Is user-facing branding clearly distinct from official ET: Legacy builds to avoid master server delisting conflicts?