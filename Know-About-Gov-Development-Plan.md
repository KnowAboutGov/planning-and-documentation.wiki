# Know About Gov (knowaboutgov.com)
## Overview
Know About Gov is a website. It's main functin is to inform citizens and voters about the workings of their governments and the people that run them. Know about gov has tools that help citizens learn about where/how to vote, where offices and services are, voting records of their elected representatives, and much more. Know About Gov is a repository for fueling informed political descussion and decisions.
## Contents of this Readme
Section | Description
------------ | -------------
Components | Lists of components for the application
Development Plan | Plans for documentation and development
Core Features | List of core features for the application
## Components of Know About Gov
### User Facing
Users can access Know About Gov at the url https:www.knowaboutgov.com/. If additional country expansion happens, then subdomains can be used e.g. uk.knowaboutgov.com or usa.knowaboutgov.com
### Developer Facing
There is an API exposed for developers located at the subdomain api.knowaboutgov.com. Additionally, datasets can be made available for data involving public record, representative information, etc.
Also available is a developer site for Knowaboutgov found at the subdomain developer.knowaboutgov.com.
## System Architecture and Development Plan
### Major Requirements for Development
* Domain name from registrar
* Cloud hosting provider for the web server
* Databse hosting
* Developer communication platform
* Document storage and DevOps tools
### Initial Develpoment Plan
#### Design and Documentation
1. Finish first round of documentation and plans __(current)__
1. Document and Finalize Core Application Architecture Decisions
    1. Web server language and system (PHP/Apache, Node.js, etc.)
    1. Web client architecture (server rendered, SPA, frameworks, etc.)
    1. Hosting and DevOps architecture (AWS, DigitalOcean, etc.)
    1. Front end design and UX decisions
1. Create a development queue for planned features
    1. Assign feature priorities
1. Expand on documentation of the core features
1. Plan initial database design (tables, authentication strategies, etc.)
    1. Source and download some datasets
1. Plan a system or select tools for DevOps testign and builds
  1. Research automated build piplines __(low priority)__
  2. Figure out accesible solution for running pre-deployment tests __(important)__
1. Refine planning documents as needed and document all feature and architecture decisions __(ongoing)__
#### Setup and Development
1. Acquire knowaboutgov.com url from registrar
1. Provision cloud hosting for web server and databases
1. Get initial application running on the hosted platform
    1. Start implementing tests for pre-deployment builds
1. Link database component with web component *still with essentially zero functionality*
    1. Database access testing
    1. Credential hiding and associated testing to make sure no passwords are in version control
    1. Credential management for developers __(less important at this stage)__
1. Design (with mockup) front end and implement basic structure (navbar, footer, etc)
1. Start work on first feature implementations
1. Iteratively develop and document new features and changes
#### Business and Financial Planning
The core application will be running in a development environment and using free or extremely low-cost tiered computing and database resources while it's main functionalities are being implemented.
##### Potential Revenue Sources
* Advertising on the site
* Sponsored Content
* Accepting of Donations
* Crowdfunding
* Premium Subscriptions
* Unlimited API uses as a service
## Core Features
### Information On Civics
Pages that give the information on civics topics and government resources. Shows the structure of government, election cycles, etc.
### Find Electoral District and Representatives
Users can type in their address and be presented with their electoral district, representatives, and election locations/date
### Find Representatives
Search for representatives by location, name, etc. and get presented with thier profile including name, location, constituency, party, voting record, etc. 
### Potential Candidates and Campaign Information
Present information about local and national candidates platforms and voting records. Data on campaign funding and other financial information.
