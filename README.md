# panelair-status

Status note for the panelAIR App licences (Sim Flight Services). **Do not delete or rename this repository.**

Twice a day a GitHub Action reads a signed note from the shop web and saves it as `panelair-alive.json`.
The panelAIR App reads this note only when it cannot reach the shop web:

- note recent: the web is alive, the licence keeps the normal 14-day rule;
- note 7 days old or more, or missing: the web is gone, and every licence keeps working for life.
