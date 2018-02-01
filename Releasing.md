# Creating a release
1. Update the PackageVersion in the MbedCloudSDK csproj file. Be aware Nuget only supports x.x.x version numbers.
2. Update the NUGET_NAME environment variable in the circle.yml file to the new version. `Mbed.Cloud.SDK.x.x.x.nupkg`
3. Merge changes into master and make sure the build is green.
4. Merge master into the build branch to run tests on production. Again make sure build is green. 
5. Merge master into release branch. On successful build the package will be uploaded to Nuget.  