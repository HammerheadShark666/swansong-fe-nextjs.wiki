### SwanSong CMS Front End (nextjs/typescript)

The SwanSong site provides the front end to the SwanSong CMS, giving users the ability to view the SwanSong CMS data.

The project uses nextjs client and server side components.

Other libraries used are:

Tailwind
Typescript

The project is made up of the following areas:
 
- [Home](./Home-Page)
- [Albums](./Albums)
- [Artists](./Artists)
- [Members](./Members) 

### Api

The project makes calls to the [SwanSong Api](https://github.com/HammerheadShark666/swansong-api/wiki).

### Hosting

The SwanSong CMS site is hosted on Azure, within an microsoft.web/staticsites service. 
 
Images are retrieved from Azure Storage Containers.

### CI/CD 

The CI/CD process is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The merge to main triggers the ci/cd pipeline workflow to build and deploy the project to the Azure Static Website **swansong-fe-uat**. 

### Code

The pipeline workflow file can be found at [azure-static-web-apps-yellow-glacier-0d171ca03.yml](https://github.com/HammerheadShark666/swansong-frontend/blob/main/.github/workflows/azure-static-web-apps-yellow-glacier-0d171ca03.yml)

### Completed Pipeline Workflow

<img src="https://user-images.githubusercontent.com/103519731/186966525-22e3f771-7577-4f4c-adca-f5931d4a0d6c.PNG" width="700"/>



