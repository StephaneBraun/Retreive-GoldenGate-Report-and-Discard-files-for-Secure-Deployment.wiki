Welcome to the Retreive-GoldenGate-Report-and-Discard-files-for-Secure-Deployment wiki!

This utility allows you to download the report and disk files of GoldenGate deployments from the connection to a Service Manager.
It works with GoldenGate Microservices Deployments in secure mode.

Prerequisites:
- JDK 1.8 minimum
- Have a properties file in the jar launch directory. Example oggConnectecure.properties

      oggUrl=https:// ip adress or alias hostname:service manager port
      defaultDir=output directory

  Example: 

      oggUrl=https://localhost:7000
      defaultDir=/u01/goldengate/reports

 
This file contains 2 parameters:
- The connection chain to the GoldenGate service manager
- The output directory for receiving report and discard files


     It is possible to have several properties files in the installation directory with different names. The name of the properties file is part of the utility's startup parameters.


Launching the utility: 2 possible methods


1 - With the user parameters, GoldenGate password of the Service Manager and properties file as parameters:


     java -jar getOggReportSecure.jar userOgg passwordOgg oggConnectSecure

![image](https://github.com/StephaneBraun/Retreive-GoldenGate-Report-and-Discard-files-for-Secure-Deployment/assets/119328984/ce556723-7aa8-4341-844d-59dd12b49889)



2 - With prompt command for the user, GoldenGate password from the Service Manager and properties file:

     java -jar getOggReportSecure.jar

![image](https://github.com/StephaneBraun/Retreive-GoldenGate-Report-and-Discard-files-for-Secure-Deployment/assets/119328984/023d9fd4-5e23-4878-9de9-469404c106ab)


The utility will automatically create under the directory declared via the defaultDir variable a subdirectory OGG_REPORT_yyyy_mm_dd_hh_mi_ss, and subdirectories corresponding to the name of the GoldenGate deployment

![image](https://github.com/StephaneBraun/Retreive-GoldenGate-Report-and-Discard-files-for-Secure-Deployment/assets/119328984/bdd3fd60-3f97-4746-80ea-9a0116ac2f3a)



