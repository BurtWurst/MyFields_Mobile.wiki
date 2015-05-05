# Introduction

Welcome to the MyFields Mobile wiki!

The MyFields Mobile app for Android and iOS is designed to provide a solution for farmers to manage their fields on the go. Many farmers currently use paper and pen to keep track of information related to their crops and fields; this app will provide a mobile interface for a farmer to bring that management into the digital age. The field management side of the app currently includes functionality for retrieving and parsing a user's field information from the MyFields website, displaying a working list of a user's fields, and displaying information about each particular field and its associated data. In the future, this data will also be editable via the field management side of the app, and will periodically be synchronized with the MyFields website.

Beyond field management, the app also includes functionality for farmers to take pest samples from their fields. Pest Management is a serious problem for most farmers, and one of the easiest ways to lose money in agriculture is by treating a field for pests when it is not yet necessary to treat. This functionality in the app provides an easy way for farmers to associate a particular pest with their field to keep track of it; beyond that, however, the app will also provide a determination of whether a field’s population of a particular pest is above acceptable levels. At the end of taking a sample, based on the data collected by the farmer, the app will output a determination to treat the field for that particular type of pest (usually by spraying insecticide). These samples are associated with a particular field and will therefore track not only the current pest levels of the field, but also the field’s history of pests. Currently, the only pest sampling in place is for Greenbug (aphid) samples, but in the future this app will include many more sampling methods.

# Design Decisions

The MyFields Mobile app is meant to provide several key features of the MyFields website for a user on the move. The critical aspects, and currently the only two implemented, are field management and pest sampling. It is also designed to work offline, as a user may not always have access to the internet when out in a field in rural Kansas (for example). Therefore, it must store both user credentials and data objects locally to the phone when not working in memory, as well as synchronizing with the website.

The target audience for this app is both individual and commercial growers, and as such, the user interface of the app is designed to be simple and straightforward, as agricultural personnel are rarely fond of complex technology. The interface is also intended to closely match the [MyFields website](http://myfields.info/), and needs to be very similar between the apps as well. This intention is to ease user transition between any of the three interfaces; i.e. a user that is familiar with the website should also be almost immediately comfortable using the Android OR iOS applications as well, and vice versa.

See the associated Design Document in the repository for more details about design decisions, diagrams, and rationale.

## Home Screen and Startup

The app achieves this by compartmentalizing each piece of functionality into its own separate views and data models. On startup, once the user has logged in if their credentials are not stored, they will be presented with a view that lists each piece of functionality the app provides; currently only field management and pest sampling. This page acts as the home screen for the app. See the [Selection Screen page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Selection-Screen) for more info.

Once a user has selected one of these individual pieces of functionality, they will be taken to the set of views necessary for interacting with that functionality.

## Field Management

The field management side of the app is designed for a user to easily find information about their fields, access data about those individual fields, and in the future, make edits to that data that will later be synchronized to the website.

To implement this ideal, the user is initially presented with a list of their fields. See the [Fields List page](https://github.com/BurtWurst/MyFields_Mobile/wiki/FieldsList) for reference.

Once a user has selected a field, they are taken to the corresponding information page regarding that field. Currently, this will display information regarding that field, as well as a dropdown of pest sample history and planting history for that field. In the future, field information will also be editable from this page, though a user must go to a [Planting page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Complete-Plantings-Info) or [Specific Pest Sample Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Specific-Pest-Sample-Info) to edit those items. See [Specific Field Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Specific-Field-Info) for reference.

From the [Specific Field Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Specific-Field-Info), a user may go to the [Specific Pest Sample Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Specific-Pest-Sample-Info) or the [Complete Plantings Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Complete-Plantings-Info) to get more information about a previous pest sample or a planting associated with this field. In the future, a user will also be able to edit their planting or pest sample history from these pages. See the above links for reference.

## Pest Sampling

The pest sampling side of the app is designed for a user to take pest samples for a particular field, to track pest movements, get treatment recommendations, and track the growth of pests throughout their fields. It is designed to closely mimic the [MyFields website](http://myfields.info/) pest sampler, and uses many resource values derived directly from the [MyFields website](http://myfields.info/), such as help text and lookup tables.

Initially, the user is presented with a list of sampling methods. See the [Pest Sampler Sample Method page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Sample-Method-Page) for more information. Once a user has clicked on a sample, the description of that sampling method will show in a popup box, with the option to continue or go back. This is to confirm that a user has selected the correct sampling method for the pest they need.

Once continue is pressed, the user will be presented with a list of their fields and asked to select one to associate with this pest sample. See the [Pest Sampler Field List page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Sample-Field-List) for more information. A pest sample must always be associated with a particular field, though in the future a user will have the option to create a new field from this page.

After a user has selected a field, a determination must be made on where to go based on the sampling method. Currently, the only implemented sampling method is the Greenbug Sample. For Greenbug samples, a user will be taken to the Control Cost and Crop Value page of the pest sampler. See [Pest Sampler Control Cost and Crop Value page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Control-Cost-and-Crop-Value) for more details. A user must select both a control cost and crop value, as these values will be used in making a treatment recommendation; therefore, if a user has not selected one or both of these values, an error popup will be generated once they click continue. Otherwise, they will continue to the Sample Stop pages.

The Sample Stop pages provide the actual means of taking a pest sample. Here, the user must follow the instructions to collect insect samples from their fields. This process may be repeated many times; in the case of a Greenbug Sample, a user may have to take a minimum of 5 sample stops or a maximum of 30. See the [Greenbug Sample Stop page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Greenbug-Sample-Stop-Page) for more info.

After all samples have been taken, the user will continue to the [Pest Sampler Notes and Other Pests page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Notes). This page provides a means for a user to record notes, or record any other pests discovered in their field. Once continue has been pressed on this page, the sample is complete and will be added to the associated field's history of samples. The user will then be taken to the overview page of this sample; see the [Specific Pest Sample Info page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Specific-Pest-Sample-Info) for more info.

# Future Work

This app is still under development, though a prototype for Greenbug Samples is working, and read-only field management is in place. See the [Future Work page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Future-Work) for more details.