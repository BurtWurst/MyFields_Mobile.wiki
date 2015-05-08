# Overview

The Control Cost and Crop Value page is designed to take in values for the crop that a pest sample is associated with, and the cost of treatment for the pest you are sampling for.

# Description

The control cost page is reachable via the pest sampler, as below. This page may be dependent on the type of sample selected; some samples may have it, some may not. The path for a Greenbug sample is shown here:

[Selection Screen](https://github.com/BurtWurst/MyFields_Mobile/wiki/Selection-Screen) > [Sample Method](https://github.com/BurtWurst/MyFields_Mobile/wiki/Sample-Method-Page) > [Field List](https://github.com/BurtWurst/MyFields_Mobile/wiki/Sample-Field-List) > Control Cost and Crop Value.

The previous page is the [Pest Sampler Field List page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Sample-Field-List). The next page will be the Sample Stop pages, which will be dependent on the sample method; a [Greenbug Sample Stop](https://github.com/BurtWurst/MyFields_Mobile/wiki/Greenbug-Sample-Stop-Page) is linked here.

The control cost and crop values are used in a lookup table to retrieve threshold values for the pest being sampled. These threshold values determine whether the pest population is above acceptable levels in the field, or whether the pest does not need to be treated.

These retrieved thresholds are used to determine a treatment recommendation for the field, depending on the sampled pest population. These values are critical to the pest sampler; therefore, they must be selected by the user. As such, an error popup is displayed to the user if one or both of the values are unselected. See below for reference:

![Values Page Error](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/ControlCostCropValueBadValues.PNG)

The user interface is seen below:

![Values Page](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/ControlCostCropValue.PNG)

This user interface is designed to be very simplistic, in line with the rest of the app. The costs are populated into drop down menus; a user may click on the relevant dropdown, and the list of values will be displayed to the user. They may then select the requisite value. See below for dropdown images:

![Crop Value](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/ControlCostCropValueCropDropdown.PNG)

![Control Cost](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/ControlCostCropValueControlDropdown.PNG)


The help text is a simple button which displays a popup with reference information, as seen below for a Greenbug sample:

![Values Help Text](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/ControlCostCropValueHelp.PNG)

# Future Work

There is no future work intended for the control cost page at the current time. There may be future work, if this page is added to other sample methods.

See the [Future Work page](https://github.com/BurtWurst/MyFields_Mobile/wiki/Future-Work) for a full listing of intended future development.