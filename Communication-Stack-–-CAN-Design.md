In AUTOSAR Classic, the CAN Stack is a set of software layers responsible for sending and receiving data over the CAN bus.

1. Application Layer + RTE:
    - The application sends/receives signals via the Runtime Environment (RTE).
    - It doesn’t need to know the details of CAN IDs or frame formats.
    - Application Layer contains Software Components (SWCs) that implement vehicle functions such as sensor data processing, control algorithms, or actuators.
    - RTE acts as middleware, automatically handling the routing of signals and service calls between SWCs and BSW modules.

2. COM
    - Primary Role: managing application-level signals and converting them to/from Protocol Data Units (I-PDUs) for transmission or reception.
    - Signal Packing: When the application (via RTE) updates a signal, COM takes that signal value and packs it into the correct position and bit offset inside an I-PDU according to the communication mapping configuration.
    - Signal Unpacking: On reception, COM unpacks the received I-PDU (from CanIf via PduR) and updates the corresponding application signals.
    - Timing & Transmission Control: COM manages periodic transmission of I-PDUs based on configured cycle times. Supports event-triggered transmission (send when value changes) and mixed mode (periodic + event-triggered).
    - Group Management: COM can enable or disable I-PDU groups, allowing certain sets of messages to be started or stopped dynamically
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