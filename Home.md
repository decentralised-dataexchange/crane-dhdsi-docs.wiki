<table>
  <tr>
    <!-- Adjust the width here as needed -->
    <td width="20%"><img src="https://github.com/decentralised-dataexchange/crane-dhdsi-docs/assets/455274/f1de7ce9-cb7a-4955-8469-7f19f5d8892b" alt="CRANE-dHDSI Logo" style="width:100%;"/></td>
    <td width="80%">This page provides essential information about the CRANE - Decentralised Health Dataspace Infrastructure (dHDSI) project, executed by Swedish companies Nordic Health Innovation, iGrant.io, and Redpill Linpro as part of the CRANE PCP initiative.</td>
  </tr>
</table>

## CRANE-PCP: Decentralised Health Dataspace Infrastructure (dHDSI)

### What is dHDSI

The Decentralised Health Data Space Infrastructure (dHDSI) is a reference architecture and prototype implementation developed within the CRANE PCP programme to enable secure, consent-based exchange of health data across organisational boundaries.

The infrastructure enables citizens, healthcare providers, social care organisations, and digital health services to discover, access, and share health data in a trusted and interoperable manner while preserving privacy, regulatory compliance, and data sovereignty.

dHDSI demonstrates how decentralised identity, digital wallets, and data intermediation services can operationalise the European Health Data Space (EHDS) vision in real healthcare scenarios.

### Architecture Overview

The dHDSI architecture follows a decentralised model in which citizens retain control of their health data while organisations exchange data through trusted intermediaries.

The infrastructure consists of three core layers that together enable secure, consent-based health data exchange across the CRANE ecosystem.

#### Citizen Wallet Layer (Realised via MyHealthEnabler)

This layer provides individuals with a digital wallet to manage and control their personal health data.

The **MyHealthEnabler** wallet allows citizens to:

- Store health-related credentials and data references
- Provide and revoke consent for data sharing
- Authorise access to personal health data
- Maintain transparency over how their data is accessed and used by services

Through the wallet, citizens remain at the centre of the data ecosystem, ensuring that health data sharing occurs only with their explicit authorisation.

#### Data Intermediation Layer (DISP)

The **Data Intermediation Service Provider (DISP)** layer acts as a trusted intermediary enabling organisations to exchange health data within the CRANE ecosystem.

DISPs facilitate:

- Discovery of available datasets and data services
- Enforcement of governance and data-sharing policies
- Management of dynamic data-sharing agreements
- Secure and auditable data exchange between ecosystem participants

They also provide **consent management and digital identity wallet functionality** to service providers participating in the CRANE data exchange ecosystem.

#### Data Marketplace Layer (Dataspace Portal)

The **Data Marketplace** layer provides a data space portal that enables participants to discover, publish, and access data services within the CRANE ecosystem.

The marketplace supports:

- Registration of datasets and data services
- Discovery of available health data resources
- Participation of healthcare providers, research organisations, and service developers
- Governance and transparency over data usage

The dataspace portal acts as the entry point for organisations to join the ecosystem, integrate services, and participate in trusted health data exchange.

Together, these three layers form the decentralised infrastructure required to support citizen-centric health data sharing and collaborative healthcare innovation.

## Links and References
* [CRANE-PCP dHDSI Challenges](https://github.com/decentralised-dataexchange/crane-dhdsi-docs/blob/main/CRANE-ChallengeBrief-(Phase-2).pdf)
* Use the links below to access the dHDSI (Decentralised Health Dataspace Infrastructure) stack deployments
  * [Reference application with MyHealthEnabler services: Healfy App for COPD self-management](https://docs.google.com/document/d/1yKGKurv1IsHfYSavPCRC4A3PmgSgE6jF9s83IkVlEjQ/edit?usp=sharing)
  * [Developer APIs and Services](https://developer.nxd.foundation/)
  * [Data Marketplace or the Virtual Data Lake](https://dataspace.nxd.foundation)
  * [Domain-Specific Services (Nordic Health Initiative Platform)](https://developer.nxd.foundation/domain)
  * [Data Intermediation Service Provider with Digital Wallets (iGrant.io)](https://demo-business.igrant.io/)
  * [Trust Anchor (NordXDataspace Ledger)](https://indy.nxd.foundation/) 
* [Example App (Data4Diabetes) for developers to use digital wallet and digital rights management SDKs](https://github.com/decentralised-dataexchange/data4diabetes-app)

**NOTE:** The Healfy App reference application for all end-user and CRANE monitoring team tests can be downloaded [here](https://docs.google.com/document/d/1yKGKurv1IsHfYSavPCRC4A3PmgSgE6jF9s83IkVlEjQ/edit?usp=sharing)

## Reference Links
* [CRANE PCP](https://crane-pcp.eu/pcp-2/)
* [iGrant.io Home](https://igrant.io/)
* [Nordic Health Initiative Home](https://www.nhiab.com/)
* [Redpill Linpro](https://www.redpill-linpro.com/en)

