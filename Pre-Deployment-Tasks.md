[[_TOC_]]

# Introduction
System Center Enterprise Dashboards solution is built on top of Power BI Reporting Services. Power BI Report Server is an on-premises report server with a web portal in which you display and manage reports and KPIs. Along with it come the tools to create Power BI reports, paginated reports, mobile reports, and KPIs. Your users can access those reports in different ways: viewing them in a web browser or mobile device, or as an email in their in-box.

## Download Power BI Reporting Server
https://powerbi.microsoft.com/en-us/report-server/

## Before you install Power BI Report Server
Hardware and software requirements
https://docs.microsoft.com/en-us/power-bi/report-server/system-requirements
Licenses and Pricing
https://powerbi.microsoft.com/en-us/pricing/
Power BI Report Server is included with SQL Server Enterprise with Software Assurance. 
https://community.powerbi.com/t5/Report-Server/Power-BI-Report-Server-pricing/td-p/257441

## Power BI License
you can find Power BI Report Server Activation Key at Volume Licensing as below screenshot.
![vlsc-download.png](/.attachments/vlsc-download-c6115d4f-22ae-424a-8de2-329a69567c3d.png)

## Install Power BI Report Server
1. Browse to Power BI Report Server Download page
2. Download **PowerBIReportServer.exe** and **PBIDesktopRS_Version.msi**
![image.png](/.attachments/image-7c922e60-aafb-4064-bac7-c6a8d2b08b2e.png)
3. Copy Power BI Report Server installation file to Report Server
4. On Welcome Page click on **Install Power BI Report Server**

![image.png](/.attachments/image-042af45a-b5a1-4905-8d0d-18a170692e21.png)


5. Select Edition, insert Power BI Report Server Key and click Next
![image.png](/.attachments/image-19e5dc98-e62d-4b5d-9cfb-665f5ca637c8.png)


6. Accept License Terms and click **Next**
![image.png](/.attachments/image-3a8c9a78-0845-4853-8fd2-c758de5c7d88.png)


7. On Install Database Engine Page, Click **Next**
![image.png](/.attachments/image-7d3be30a-c6fc-4cc6-91b4-2c07c4837d8c.png)


8. On Installation Path, Select Install Location and Click **Install**
![image.png](/.attachments/image-01a992be-e5c1-4ca0-8587-198138a2cfe4.png)



## Configure Power BI Report Server

After Installation Completes, click on **Configure report server**. also, you can find this in start menu in case you want to do this task later.
![image.png](/.attachments/image-5b13e163-6bee-4a33-b579-08dde7284746.png)

This will open Report Server Configuration Manager

1. Select Server name and Report server instance then click **Connect**
![image.png](/.attachments/image-5d1f3e61-c561-40e9-9038-956ac0ad3294.png)

2. On report server status page, make sure report service status is started.
![image.png](/.attachments/image-8f7e3563-9e53-47f5-a56f-30c21b9c4937.png)

3. Click **Service Account** tab. Select required account to run Report Server service and click **Apply**
 ![image.png](/.attachments/image-b1003443-3084-418b-ac4c-8f02ea73111a.png)

4. Select **Web Service URL** tab and Click **Apply**
![image.png](/.attachments/image-c7875a6c-9c37-4a76-9a27-0b0cd47f7610.png)

5. Select **Database** tab, Click on **Change Database**
![image.png](/.attachments/image-15270f5d-ac8e-461c-83af-dc696c4aa662.png)

6. on Change Database Windows, select **Create a new report server database** and click **Next**
![image.png](/.attachments/image-729fefa8-5cd4-4242-a240-13a473ccd171.png)

7. Write SQL Server DB Engine that will host Report Server database. Click **Test Connection** and confirm Test Connection succeed then click **Ok** then Click **Next**
![image.png](/.attachments/image-7df98a63-bef8-4957-9261-cffab6da6b01.png)

8. Enter Database name or keep default name then click **Next**
![image.png](/.attachments/image-215c363a-2e2d-455b-90a5-d48df13315c1.png)

9. make sure credentials set properly to create required database and click **Next**
![image.png](/.attachments/image-77a45f6f-aac7-46b7-a254-25d8876d8157.png)

10. in Summary Page, verify information and click **Next**
![image.png](/.attachments/image-69091ea8-878d-445f-8744-da2aa667f83d.png)

11. Make sure Database created successfully and click **Finish**
![image.png](/.attachments/image-7d5e2d53-9f38-481b-9301-e51fa7b1559d.png)

12. Select **Web Portal URL** page and Click **Apply**
![image.png](/.attachments/image-65c90611-26b8-4ac3-8b70-44d817003d66.png)

13. Verify Web Portal URL deployment succeed and **click on the URL**
![image.png](/.attachments/image-80451a07-b3d1-4159-93bf-64d98cb42359.png)

14. Make sure Report Server URL is working fine.
![image.png](/.attachments/image-f80d8609-3b99-4d7a-95eb-dd8a6bc5c1b6.png)

