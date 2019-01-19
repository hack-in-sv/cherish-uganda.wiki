The MVP will focus on the development of a mobile app to collect field survey data for children for use by Cherish Uganda, specifically, the UNESCO-developed Child Status Index (CSI) that the Ugandan government has requested Cherish Uganda use. See [Child Status Index (CSI) Resources](https://github.com/hack-in-sv/cherish-uganda/wiki/Child-Status-Index-(CSI)-Resources) for background on the survey instrument.

## Motivation

### Impact

Identifying children at risk of abandonment or neglect, providing support to their families before they enter residential care and providing ongoing support to children who are re-united with family members friends are among the highest strategic priorities for Cherish Uganda. This represents a shift from NGOs providing direct care to needy individuals, to cultivating strong, healthy communities that are less reliant on governmental and NGO support.

This product will enable Cherish Uganda to more easily record field surveys, organize and share the recorded data and to analyze that data in order to identify trends and prioritize intervention.

### Product

The CSI mobile app MVP will allow us to: 

* evaluate the feasibility of using a mobile app in a field setting with its mix of technical and sociological challenges
* introduce a structured data collection format and provide a baseline to iterate on what information is collected during field surveys
* enable metric driven evaluation of the survey instrument itself along with various interventions
* establish the technical core of the platform with support for staff accounts, identification of children and tracking interactions with children and families over time

## Features

* Google Forms-based implementation of the CSI survey instrument (see [#1](https://github.com/hack-in-sv/cherish-uganda/issues/1), [#7](https://github.com/hack-in-sv/cherish-uganda/issues/7))
* Core web-based application (see [#2](https://github.com/hack-in-sv/cherish-uganda/issues/2), [#5](https://github.com/hack-in-sv/cherish-uganda/issues/5))
* Staff account management (see [#4](https://github.com/hack-in-sv/cherish-uganda/issues/4), [#4](https://github.com/hack-in-sv/cherish-uganda/issues/4))
* Child profile page (see [#6](https://github.com/hack-in-sv/cherish-uganda/issues/6))
* Administrator dashboard (see [#9](https://github.com/hack-in-sv/cherish-uganda/issues/9))
* Survey response view (see [#8](https://github.com/hack-in-sv/cherish-uganda/issues/8))

We'll use the [MVP Project](https://github.com/hack-in-sv/cherish-uganda/projects/1) to track issues and work in progress against the [MVP Milestone](https://github.com/hack-in-sv/cherish-uganda/milestone/1)

Once these features are completed, we will revisit the survey instrument and consider implementing a custom UI. This will likely constitute the next phase of development.

## Tech Stack (provisional)

### Mobile App

Initially, we'll use Google Forms to collect survey data and Google Script triggers to manipulate that data and send it to our back-end application. 

Eventually, this will need to be a more-full featured app which may be progressive web app or native app. The principal target is Android devices and/or tablets. 

### Main App, Server Side

* Node+Express
* PostgreSQL
* Sequelize (ORM)
* PassportJS (Auth) with Google's OAuth2.0 to authenticate only Cherish Uganda email accounts
* Nunjucks (view templates)
* Heroku (hosting)
* GitHub (hosting)
* CircleCI (automated build infrastructure)

### Main App, Front End

TBD. Initially this may be minimal, but will need to discuss HTML/CSS framework (Bootstrap, SemanticUI), React vs Vue, etc.

