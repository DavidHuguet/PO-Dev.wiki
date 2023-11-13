```mermaid
flowchart TD
    campaign[(Campaign)]
    logs[(logs)]
    bi[(bi)]
    bi.temp[(bi.temp)]
    referential[(referential)]
 
    MobileApp-->|API|campaign
    ETL<-->campaign
    referential-->ETL
    ETL-->bi
    ETL-->logs
    ETL<-->bi.temp
    label[(label)]
    bi-->IA
    label-->IA
```
<BR>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Campaign">Campaign</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Logs">Logs</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90BI">BI</a>
<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Label">Label</a>