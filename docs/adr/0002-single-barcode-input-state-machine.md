# Single Barcode Input UI Flow with State Machine

## Context
Operators on the assembly line scan two distinct barcodes using a single physical keyboard-emulator barcode scanner: first the product's Serial Number (SN), and later the Tray barcode (only if the dust check result is OK). Requiring the operator to manually select different text boxes in the UI using a mouse or keyboard would significantly slow down the cycle time.

## Decision
We decided to route all barcode scanner inputs to a single input field (`ui_mac_input`) and manage the input interpretation via an implicit state machine inside `MainWindowController.handle_mac_input_changed`. The input is classified and processed based on its length/prefix and the current inspection state (`is_abnormal`).

## Consequences
- Operators can scan both barcodes consecutively without manual UI interaction.
- The UI controller logic is tightly coupled to the scanning state, making UI testing and refactoring more complex.
- Barcode format modifications (e.g. prefix change or minimum length change) must be synchronized in both config and validation logic.
