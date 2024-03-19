The following is the list of all hardware components that can be initially tested before proceeding further with the development of the solution.

<details><summary><ins><em>Click to show graph Overview...</em></ins></summary>


```mermaid
graph LR
    IPC(Initial Physical Condition Check) --> XBS(Xiao BLE Sense)
    IPC --> GNSS(GNSS Gps Module)
    IPC --> GSM(GSM/2G Module)
    IPC --> Electromagnet
    IPC --> Buzzer
    IPC --> Battery
    IPC --> NFC(NFC Antenna Molex 1462360031 - plugged to XIAO)
    IPC --> PCB

    XBS --> PoweredOnXBS(Powered On)
    XBS --> iNEMO(iNEMO inertial module)
    XBS --> Bluetooth

    GNSS --> PoweredOnGNSS(Powered On)
    GNSS --> SignalAcquisition(Signal acquisition Testing)
    GNSS --> PositionAccuracy(Position Accuracy Testing)

    GSM --> PoweredOnGSM(Powered On)
    GSM --> SIMCardDetection(SIM Card detection)
    GSM --> GPRSAutoConn(GPRS Automatic Connection)
    GSM --> DataTrans(Data Transmission)

    Electromagnet --> TT(Trigger Test)

    Buzzer --> PerfTest(Performance Test - sound level)

    Battery --> VoltCap(Voltage and Capacity)
    Battery --> ChargeDischarge(Charge/Discharge cycles)
    Battery --> TempMon(Temperature Monitoring)

    NFC --> RnW(Read and Write functionality test)

    PCB --> VisInsp(Visual Inspection)

    classDef default fill:#AFEEEE,stroke:#5F9EA0,stroke-width:1px;

```

</details>


