# STEP 0 — Initial Audit

Before writing any code, generate an inventory of the existing project.

## Commands

```bash
# List all relevant files
find . -name "*.js" -o -name "*.html" -o -name "*.css" | grep -v node_modules

# Analyze existing Shadow DOM components
grep -r "customElements.define" renderer/

# Identify IPC contracts (preload.js)
cat preload.js
```

## Deliverable: `migration-audit.md`

### Components to migrate

| Name | Type | Complexity | IPC Dependencies |
|---|---|---|---|
| cms-camera | Shadow DOM | Medium | timeline:event, window.monitoring |
| cms-login | Shadow DOM | Low | window.auth |

### IPC channels mapped
List each `window.*` from the preload and its corresponding hook or API layer.

### Global state identified
What goes to React Context, what to Zustand/Redux, what stays local.

### Technical risks
Anticipated issues: runtime CSS loading, untyped events, canvas, etc.
