This is the presentation on how to leverage Dataverse link to Fabric.

Connect BPP and BPA with Fabric Link provides a detailed guide on connecting Business Performance Analytics (BPA) to Business Performance Platform (BPP) using Microsoft Fabric Link. 
The zip file is the Dataflow build within this presentation, this solution will provide you the Dataflow and transformation already build that you can leverage after you have created the different tables.


Here are the key points:

Installation and Configuration:

The prerequisites for installing Business Performance Analytics (BPA) include having a Power BI premium capacity license or Fabric capacity, and ensuring the workspace linked to Dataverse is assigned to premium or Fabric capacity in the same region as the BPA Dataverse environment1.
The Dataverse environment must be linked to a Fabric tenant, and the connection should be verified in Power BI settings1.
Creating BPA Link to Microsoft Fabric:

The process involves creating a SQL connection to connect to the Lake House and retrieve tables1.
Importing Dataflow as a solution from GitHub and updating all connections with the SQL Connection String from the Dataverse Link to Fabric1.
Importing Tables:

Detailed steps for importing various tables such as GL Account Table, Dim Date Table Dimension, Ledger Table, and Currency Table1.
Each table import includes specific columns and SQL connection strings to be used1.
Creating Data Cubes:

Instructions for creating General Ledger (GL) Data Cube and Budget Data Cube1.
The process includes grouping rows, filtering rows, and transforming column types1.
Linking Dataverse to Fabric:

Steps to link Dataverse to Fabric and import financial dimensions1.
Creating reporting dimensions such as Business Unit and Legal Entity1.
Exporting Dataflow as a Solution:

Explanation of solution-aware dataflows and their benefits for application lifecycle management (ALM)1.
The presentation provides a comprehensive guide with detailed steps and SQL scripts to successfully connect BPA to BPP using Fabric Link. 


[Connect BPP and BPA with Fabric Link.pdf](https://github.com/user-attachments/files/18378148/Connect.BPP.and.BPA.with.Fabric.Link.pdf)


[BPAtoBPPDataflows_1_0_0_2.zip](https://github.com/user-attachments/files/18375914/BPAtoBPPDataflows_1_0_0_2.zip)
