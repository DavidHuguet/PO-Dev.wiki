```mermaid
flowchart TD
    campaign[(Campaign)]
    logs[(logs)]
    BI[(BI)]
    BI.temp[(BI.temp)]
    referential[(referential)]
 
    MobileApp-->|API|campaign
    ETL<-->campaign
    referential-->ETL
    ETL-->BI
    ETL-->logs
    ETL<-->BI.temp
    label[(label)]
    BI-->IA
    label-->IA
```
<BR>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Campaign">Campaign</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Logs">Logs</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90BI">BI</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90BItemp">BITemp</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Label">Label</a>
