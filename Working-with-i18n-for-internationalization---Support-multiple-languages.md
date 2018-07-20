# Introduction

The xCoLab can support several languages when enabled. This feature and the documentation are still under development - stay tuned for updates!

# Feature setup and configuration

Not every CoLab needs to support i18n, so there is a feature flag to control whether i18n is available. By default, the i18n feature is disabled.

To enable it, set the ConfigurationAttribute IS_I18N_ACTIVE to true (or set it to false if you want to disable i18n).

## How to control the ConfigurationAttribute IS_I18N_ACTIVE

Many of the XCoLab configuration parameters are stored in the database table xcolab_ConfigurationAttribute. This table has a "name" field which matches the name of the attribute, and "numericValue", "stringValue" and "realValue" fields to hold the value of the parameter, depending on its data type.

