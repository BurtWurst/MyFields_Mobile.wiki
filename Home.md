# Introduction

Welcome to the MyFields Mobile wiki!

The MyFields Mobile app for Android and iOS is designed to provide a solution for farmers to manage their fields on the go. Many farmers currently use paper and pen to keep track of information related to their crops and fields; this app will provide a mobile interface for a farmer to bring that management into the digital age. The field management side of the app currently includes functionality for retrieving and parsing a user's field information from the MyFields website, displaying a working list of a user's fields, and displaying information about each particular field and its associated data. In the future, this data will also be editable via the field management side of the app, and will periodically be synchronized with the MyFields website.

Beyond field management, the app also includes functionality for farmers to take pest samples from their fields. Pest Management is a serious problem for most farmers, and one of the easiest ways to lose money in agriculture is by treating a field for pests when it is not yet necessary to treat. This functionality in the app provides an easy way for farmers to associate a particular pest with their field to keep track of it; beyond that, however, the app will also provide a determination of whether a field’s population of a particular pest is above acceptable levels. At the end of taking a sample, based on the data collected by the farmer, the app will output a determination to treat the field for that particular type of pest (usually by spraying insecticide). These samples are associated with a particular field and will therefore track not only the current pest levels of the field, but also the field’s history of pests. Currently, the only pest sampling in place is for Greenbug (aphid) samples, but in the future this app will include many more sampling methods.

# Design Decisions

The MyFields Mobile app is meant to provide several key features of the MyFields website for a user on the move. The critical aspects, and currently the only two implemented, are field management and pest sampling. It is also designed to work offline, as a user may not always have access to the internet when out in a field in rural Kansas (for example). Therefore, it must store both user credentials and data objects locally to the phone when not working in memory, as well as synchronizing with the website.

## Home Screen and Startup

The app achieves this by compartmentalizing each piece of functionality into its own separate views and data models. On startup, once the user has logged in if their credentials are not stored, they will be presented with a view that lists each piece of functionality the app provides; currently only field management and pest sampling. This page acts as the home screen for the app.

< ADD SCREENSHOTS >

Once a user has selected one of these individual pieces of functionality, they will be taken to the set of views necessary for interacting with that functionality.

## Field Management

The field management side of the app is designed for a user to easily find information about their fields, access data about those individual fields, and in the future, make edits to that data that will later be synchronized to the website.

To implement this ideal, the user is initially presented with a list of their fields. See the FieldList < ADD LINK HERE > page for reference.

Once a user has selected a field, they are taken to the corresponding information page regarding that field. Currently, this will display information regarding that field, as well as a dropdown of pest sample history and planting history for that field. In the future, field information will also be editable from this page, though a user must go to a Planting < ADD LINK HERE > page or Pest Sample < ADD LINK HERE > page to edit those items. See SpecificFieldInfo < ADD LINK HERE > page for reference.

From the SpecificFieldInfo < ADD LINK HERE > page, a user may go to the SpecificPestSampleInfo < ADD LINK HERE > page or the SpecificPlantingInfo < ADD LINK HERE > page to get more information about a previous pest sample or a planting associated with this field. In the future, a user will also be able to edit their planting or pest sample history from these pages. See the previous links for reference.