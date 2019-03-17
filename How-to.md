# Build Texeled requirement
 - Only for Windows.
 -  Windows SDK and DirectX are required for building Texeled
 - [DirectX End-User Runtime](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=35) for DirectX 11

# Build Texeled
 - Launch `scripts/InitSubmodules.bat` for cloning all submodules
 - Launch `scripts/EmbedResources.bat` for converting binaries resources to cpp/h
 - Launch `scripts/build 2017.bat` for generating Visual Studio 2017 solution
 - Open the generated solution `.projects/vs2017/ImWindow.sln`
 - And build the solution
