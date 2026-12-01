<div align="center" markdown>
<img src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/poster-export-pcd.jpg">

# Export Point Clouds Project in Supervisely Format

<p align="center">
  <a href="#Overview">Overview</a> •
  <a href="#How-To-Run">How To Run</a> •
  <a href="#How-To-Use">How To Use</a> •
  <a href="#Demo-Projects">Demo Projects</a>
</p>


[![](https://img.shields.io/badge/supervisely-ecosystem-brightgreen)](https://ecosystem.supervisely.com/apps/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format)
[![](https://img.shields.io/badge/slack-chat-green.svg?logo=slack)](https://supervisely.com/slack)
![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format)
[![views](https://app.supervisely.com/img/badges/views/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format.png)](https://supervisely.com)
[![runs](https://app.supervisely.com/img/badges/runs/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format.png)](https://supervisely.com)


</div>

# Overview

Export Point Clouds project in Supervisely format. It is possible to download both point clouds and annotations or only annotations. Annotations-only export skips point cloud files (empty placeholders keep the project structure) and photo context images.

# How To Run 

1. Run app from the ecosystem or context menu of **Point Clouds Project** → `Download` → `Export Point Clouds Project in Supervisely Format`

<div align="center">
<img src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/project-context-menu.png" width="90%"/>
</div>

2. Define export settings in modal window and press the **Run** button

<div align="center" markdown>
<img src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/modal.png" width="650"/>
</div>

# How To Use 

1. Wait for the app to process your data, once done, a link for download will become available

<div align="center">
<img src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/tasks.png" width="90%"/>
</div>

2. Result archive will be available for download by link at `Tasks` page or from `Team Files` by the following path:

* `Team Files` → `tmp` → `supervisely` → `export` → `Export Point Clouds Project in Supervisely Format` → `<task_id>_<projectId>_<projectName>.tar`
<div align="center">
<img src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/team-files.png" width="90%"/>
</div>

# Demo Projects

You can export these projects from ecosystem to see examples of project structure.

<a href="https://ecosystem.supervisely.com/projects/demo-pointcloud-project" target="_blank"><img data-key="sly-module-link" data-module-slug="supervisely-ecosystem/demo-pointcloud-project" src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/demo-pcd.png" width="300px" margin-bottom="10px"/>  </a>

<a href="https://ecosystem.supervisely.com/projects/demo-pointcloud-project-annotated" target="_blank"><img data-key="sly-module-link" data-module-slug="supervisely-ecosystem/demo-pointcloud-project-annotated" src="https://github.com/supervisely-ecosystem/export-pointclouds-project-in-supervisely-format/releases/download/v1.1.8/demo-pcd-labels.png" width="300px" margin-bottom="10px" /> </a>

