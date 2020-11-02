# Food Truck Hunter Project
---
1. [Introduction]    
2. [Description]   
3. [Requirements]  
  3.1 [UI Requirements]    
4. [Prioritization]    
5. [Diagrams]    

## 1. Introduction
### 1.1 Objective
Food Truck Hunter is an IOS application aimed to help consumers and vendors find one another. This document contains a collection of requirements for the development of this application. These requirements will be beneficial for the software development and provides an outline of the overall project to keep the developers and clients on track. 

### 1.2 Scope
This application serves to help individuals to find good food cooked in mobile kitchens and in return allow food trucks to gain new customers and feedback. The application provides tools such as map, favorite, reviews, and much more to help make searching easier. Food Truck Hunter will be free for everyone to download from the App Store.

The application will be used by two types of users, user and vendor. Both are required to create an account, which will allow them to access functionalities of application. The account creation and sign in is handled with Google Firebase and Firestore API. After either one creates an account, they will be able to use their credentials to sign in. Users and vendors will have two different views. Users will be taken to a screen showing a list of their favorite food trucks. In addition, they will have access to a map with search functionality and their account settings and information. Meanwhile, vendors will be taken to a dashboard that contains their weekly schedule and location. However, both users and vendors data are stored on Google Firestore.

### 1.3 Definitions, Acronyms, and Abbreviations     
As described earlier, there are two types of users: user and vendor. When the word *users* (plural form of user) is referenced, it does not include vendors unless specified. For example, “both users” will refer to users and vendors. However, to avoid any confusion, the type of users will be referred to as user and vendor throughout the document. In addition, throughout the documentation, the word vendor and food truck will be used interchangeably.

### 1.4 Overview
The wiki provides the description of the application's scope. The descriptions are sectioned to help

## 2. Description
### 2.1 Components
The product is composed of three main components: client, authentication, and database.

#### 2.1.1 The Client
The client is the application which the both user and vendor uses. The application could be downloaded from the App Store. The application will make direct API to Google Firebase Authentication and Firestore.  

#### 2.1.2 The Authentication
This component is crucial as it handles the authentication of the client and users. Once the user is authenticated, the user is taken to their landing page.

#### 2.1.3 The Database
The database used for this project is Google Cloud Firestore, which is a NoSQL database. The database contains data such as users and vendors information, user’s favorite food trucks, vendor’s week schedule, vendor’s food menus, and vendor’s locations coordinates. Data is queried directly by the client and to protect the documents from being tampered by users and vendors each collection is protected by its own rules to protect the documents. Thus, users and vendors can only modify their data.  

An example of the Users Collection
* Users (Collections)
  * 9jl3eDTSgRT3SQojjboy (Document)
    * email: [bbob@email.com](#)
    * favorites: [Chicken Shack, Maria's Taco, Mediterranean Wrap]
    * first_name: Billy
    * id: 32401203;
    * last_name: Bob
    * phone: 5593001001
    * profile_img: ./img12.jpg
    * reivew_count: 5
    * status: basic
  * 2te3eFdhGeY2WP3ipTqw (Document)
    * email: [bobthebuilder@email.com](#)
    * favorites: [Buck Wild Wings]
    * first_name: Bob
    * id: 32341239
    * last_name: The Builder
    * phone: 5593334444
    * profile_img: ./img12.jpg
    * reivew_count: 1
    * status: basic

### 2.2 Users

### 2.3 Vendors

## 3. Requirements

## 4. Prioritization

## 5. Diagrams

[Introduction]: #1-introduction
[Description]: #2-description
[Requirements]: #3-requirements
[UI Requirements]: #3-1-ui-requirements
[Prioritization]: #4-prioritization
[Diagrams]: #5-diagrams
