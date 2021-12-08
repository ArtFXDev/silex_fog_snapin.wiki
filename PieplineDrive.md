# PipelineDrive

Snapin for P drive for 5RN project.
Only for 5RN computer.

## Why ?
We need to create a P: drive mount on D:/PIPELINE, for repath file on submit.
When task is send to a blade, one command in task will create a P: in tars or ana, depends on project.


```
📦pipeline-drive
 ┣ 📜Montage_marvin.bat // add net use for P: 
 ┣ 📜set-drive-pipeline.bat // exec set-drive-pipeline.ps1
 ┣ 📜set-drive-pipeline.ps1 // replace marvin in shell:startup to add P: mapped on D:/PIPELINE
 ┗ 📜snapin.png  // screenshot of fog snapin

```