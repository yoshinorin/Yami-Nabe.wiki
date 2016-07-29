```cmd
MSBuild.SonarQube.Runner.exe begin /k:"sonarqube_project_key" /n:"sonarqube_project_name" /v:"sonarqube_project_version"

b.Build the project. For example:

Refer to the Compatibility with Visual Studio and MSBuild notes.

"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" /t:Rebuild

c.MSBuild.SonarQube.Runner.exe end
```