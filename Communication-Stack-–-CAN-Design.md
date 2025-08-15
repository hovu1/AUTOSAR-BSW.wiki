In AUTOSAR Classic, the CAN Stack is a set of software layers responsible for sending and receiving data over the CAN bus.

1. Application Layer + RTE:
    - The application sends/receives signals via the Runtime Environment (RTE).
    - It doesn’t need to know the details of CAN IDs or frame formats.

2. COM
    - Packs multiple signals into an I-PDU before transmission.
    - Unpacks received I-PDUs into signals.

3. PDU Router (PduR)
    - Routes PDUs from COM or CanTp down to CanIf.
    - Allows routing configuration changes without modifying application code.

4. CanTp (Transport Protocol)
    - Segments and reassembles data when size > 8 bytes (CAN) or > 64 bytes (CAN FD).
    - Commonly used for diagnostics (UDS) or file transfer.

5. CanIf (CAN Interface)
    - Provides a standard API between upper layers and the CAN driver.
    - Manages Tx/Rx buffers and triggers TxConfirmation & RxIndication.

6. CanDrv (CAN Driver – MCAL)
    - Controls the MCU’s CAN controller.
    - Sends/receives physical CAN frames through the CAN transceiver.