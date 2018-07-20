# Introduction

The xCoLab can support several languages when enabled. This feature and the documentation are still under development - stay tuned for updates!

# Feature setup and configuration

Not every CoLab needs to support i18n, so there is a feature flag to control whether i18n is available. By default, the i18n feature is disabled.

To enable it, set the ConfigurationAttribute IS_I18N_ACTIVE to true (or set it to false if you want to disable i18n).

## How to control the ConfigurationAttribute IS_I18N_ACTIVE

Many of the XCoLab configuration parameters are stored in the database table xcolab_ConfigurationAttribute. This table has a "name" field which matches the name of the attribute, and "numericValue", "stringValue" and "realValue" fields to hold the value of the parameter, depending on its data type.

If an attribute is not present in this table, it will use the default value. For i18n, this is the case by default, so to enable it the first time you can execute the following SQL sentence:

`INSERT INTO xcolab_ConfigurationAttribute (name, additionalId, stringValue) VALUES ('IS_I18N_ACTIVE', 0, 'true');`

Once the register exists, you can deactivate it again either by deleting the register or toggling the boolean value as in:

`UPDATE xcolab_ConfigurationAttribute SET stringValue='false' WHERE name='IS_I18N_ACTIVE';`

For the change to take effect, it is necessary to restart the service.

# Determining the user's preferred language

The user's language is determined as follows:

  1. If a member is logged in, this member's preferred locale is used. 
  2. If there is a preferred locale set in the browser's session, it is used.
  3. Otherwise, the default locale (en_US) is used.

A visitor can change this preference by using either the language dropdown in the menu bar on the top of the screen, or in the footer. This automatically stores the new preference in the browser's session and, if they are logged in, in their profile.
