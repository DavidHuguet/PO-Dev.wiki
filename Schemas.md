<link href="https://cdnjs.cloudflare.com/ajax/libs/mermaid/7.0.0/mermaid.css" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/7.0.0/mermaid.js"></script>
```mermaid
flowchart TD
    campaign[(<a href="https://github.com/DavidHuguet/PO-Dev/wiki/Physical%E2%80%90Model%E2%80%90Campaign">Campaign</a>)]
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
