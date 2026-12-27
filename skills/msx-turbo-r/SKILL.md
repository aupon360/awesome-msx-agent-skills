---
name: msx-turbo-r
description: RAM execution, page break, system timer and FM wait on MSX turbo R. Use to make it faster.
---

# MSX turbo R

- Program in RAM is faster. Transfer from ROM to RAM, then execute.
- Watch page break. Crossing a 16KB page can erase yourself on slot switch. Keep stack inside the page.
- Use the system timer. Do not time with software loops.
- FM in high-speed mode breaks without register-write wait. Build assuming wait.
