**Update**  
[2017-07-27]  
A new Developers Guide is on its way and will become available at   
http://www.surveyproject.org/Support/Helpfiles/GuidesManuals/tabid/300/Default.aspx

Expected publication within one week.


***



Brief instructions on how to install the SP™ Web Application Project (WAP): 

**Survey v. 2.* Web Application Project**

Installation instructions for MS Visual Studio Community:

1. Download or clone the sourcecode from the Github repository
- instructions on how to download, clone or fork can be found at the Github site: [https://help.github.com/](https://help.github.com/)

- in case of downloading: save the source code to a directory from where you want to start developing the application (unblock! the zipfile, unzip, set read/write options, use administrator account)

2. Create a Mssqlserver database: 
- use the SP sql scripts
- scripts can be found in the SurveyWAP/_SqlDatabase directory

2b. Adjust the web.config file in the SurveyWAP webroot
- set database connection (mssql server, dbasename, username, password)
- adjust the mailserver settings (smtp server, username, password)

Note: as of SP 2.4 certain web.config settings can be changed after the installation from inside the SP tool (menu System Settings) as well.

3. Create an IIS webapplication (.NET 4.* /PipeLine mode: integrated): 
- default url: http://localhost/[surveyprojectname]
- don't forget to change the SurveyWAP.csproj file in the SurveyWAP directory and adjust the url in : <IISUrl>http://localhost/[SurveyProjectName]</IISUrl>) 


4. Start MS Visual Studio Community (or other)
- in case of making direct use of a local webserver: start VS as an Administrator (right click)
- open the NSurvey_WebAdmin.sln solution file
- 7 projects + 1 webapplication should now open
- right click Solution 'Nsurvey_Webadmin' (8 projects): select build solution
- check the output and errorlist to make any corrections (e.g. check or repair references)

Note: warnings can be ignored.

5. Once the solution and projects are up and running you can start programming and developing.
- for any further instructions on how to share your code and changes please check the Surveyproject websites at:

a. http://www.surveyproject.org
b. http://survey.codeplex.com (historic data only) or this site

Any questions can be posted to mail@surveyproject.org or posted to the forums of http://www.surveyproject.org.

6. More backgroundinformation on the use and development of Web Application Projects can be found at:
- http://webproject.scottgu.com/CSharp/HelloWorld/Helloworld.aspx