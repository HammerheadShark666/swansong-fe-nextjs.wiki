### SwanSong CMS Front End (nextjs/typescript)

The SwanSong site provides the front end to the SwanSong CMS, giving users the ability to view the SwanSong CMS data.

The project uses nextjs client and server side components.

Other libraries used are:

* Tailwind
* Typescript

The project is made up of the following areas:
 
- [Home](./Home-Page)
- [Albums](./Albums)
- [Artists](./Artists)
- [Members](./Members) 
- [Search Results](./Search-Results) 

### Api

The project makes calls to the [SwanSong Api](https://github.com/HammerheadShark666/swansong-api/wiki).

### Hosting

The SwanSong CMS site is hosted on Azure, within an web app service. 
 
Images are retrieved from Azure Storage Containers.

### CI/CD 

The CI/CD process is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The merge to main triggers the ci/cd pipeline workflow to build and deploy the project to the Azure Web App **prod-app-swansong-nextjs**. 

### Code

The pipeline workflow file can be found at [main_swansong-fe-nextjs.yml](https://github.com/HammerheadShark666/swansong-fe-nextjs/blob/main/.github/workflows/main_swansong-fe-nextjs.yml)

### Completed Pipeline Workflow

<img src="https://github.com/user-attachments/assets/9613f19c-c50a-4d3f-ba1f-ed90ae3cc50f" width="700"/>

 


