# 🔎 DeepScan Mode

DeepScan mode is designed for sections that hide full content behind a **"Show all"** modal.

## How it works:
1. Detects sections with modals (e.g., Experience, Education).
2. Adds a `DeepScan This Section` button under each.
3. After you manually open the modal:
   - Click **Extract All** in the sidebar.
   - Yale3 pulls the expanded data using `ds_selectors`.

---

## Tips
- Modal must be fully open for extraction to succeed.
- Works best on stable LinkedIn UI (not in experiments).
