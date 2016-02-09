## Introduction

The Climate CoLab's web application is based on the open source portal Liferay, which is a framework and CMS for JEE applications and runs on Apache Tomcat. 

Liferay comes with a lot of basic functionality such as user and user role management, content management tools and server administration tasks. Furthermore, it can be extended using [Portlets](http://en.wikipedia.org/wiki/Portlet). The dependencies of Liferay and its submodules are managed using [Maven](http://maven.apache.org/). 

## Database

Liferay uses a facade pattern to provide access to the database. Internally, a MySQL database is used. The application and portlets use the service layer facade to retrieve and change data. The service layer offers object-relational mapping (ORM). Methods concerned with the data model should be directly implemented in the service layer. Thus implementations can be shared across different portlets and parts of the application.

## Portlets

A portlet is an independent software fragment, which can be written using different technologies and languages, as long as it fulfils the portlet contract. Portlets can be displayed on any page of the portal. Most portlets in XCoLab are written using Spring MVC. They are located inside the `portlets/` directory.

For a detailed description how to create a new Spring portlet, and how to create a new model in the service layer, please follow the instruction [Create a New Spring Portlet](https://github.com/CCI-MIT/XCoLab/wiki/Create-a-New-Spring-Portlet).

The steps how to add an existing portlet to a page are described in this [explanation video](https://www.dropbox.com/s/iq4r1kref2fh3fs/createpageaddportlet.mov).

## Extended Functionality of XCoLab

All advanced features of the XCoLab platform, such as the contests with its different phases and proposals, the messaging system or the activity feed, are realized using portlets. You can get an overview over the custom parts of the platform by browsing through the portlets directory. 

The template and CSS files which define the design and look of the web platform are found in `themes/climatecolab-theme`. If you change any of the CSS code, you need to run `mvn clean compile liferay:build-css package liferay:deploy` inside this directory.


## Get Started

Now it's time to improve the XCoLab! To get started with developing, follow the [Development Environment Setup](https://github.com/CCI-MIT/XCoLab/wiki/Development-Environment-Setup).