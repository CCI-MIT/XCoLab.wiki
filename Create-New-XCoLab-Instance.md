## Initial Database Setup
### Prerequisites

## Database Attributes
### Configuration Attributes

Configuration attributes are used to tune different features throughout the CoLab. Each attribute has a default value. To override the default value, create a new entry in the `admin__configuration_attribute` database table.

| Attribute | Type | Default Value | Description |
| --- | --- | --- | --- |
| COLAB_NAME | String | xCoLab | Name of the CoLab. |
| ACTIVE_THEME | ColabTheme | ColabTheme.CLIMATE_COLAB | Name of the enum instance used to define the theme in the `ColabTheme` enum. |
| META_PAGE_KEYWORDS | String | "" | Meta keywords for the CoLab instance. |
| META_PAGE_DESCRIPTION | String | "" | Meta description for the CoLab instance. |
| LANDING_PAGE_BANNER_CONTENT_ARTICLE_ID | Long | 4 | ID of the entry in table `content__content_article` that should be used as the landing page banner |
| LANDING_PAGE_BOTTOM_CONTENT_ARTICLE_ID | Long | 5 | ID of the entry in table `content__content_article` that should be used as the landing page bottom article |
| MEMBERS_CONTENT_ARTICLE_ID | Long | 6 | ID of the entry in table `content__content_article` that should be used as the members content article. |
| DISCUSSION_CONTENT_ARTICLE_ID | Long | 7 | ID of the entry in table `content__content_article` that should be used as the discussion content article. |
| FOOTER_CONTENT_ARTICLE_ID | Long | - | ID of the entry in table `content__content_article` that should be used as the footer |


### Contest Type Attributes

## Customization
### Themes
Here are the steps to create a new custom theme for your XCoLab instance:

1. Go to the file:
```
XCoLab/util/xcolab-utils/src/main/java/org/xcolab/util/enums/theme/ColabTheme.java
```

2. Create a new enum using the following constructor:
```java
ColabTheme(String primaryColorHex, int logoWidth, boolean hasCustomStylesheet)
```
where:
- **primaryColorHex**: hexadecimal code of the platform primary color
- **logoWidth**: width of the 
- **hasCustomStylesheet**: enables a custom 

### Stylesheets

You can read more about stylesheets in the [Working with stylesheets](https://github.com/CCI-MIT/XCoLab/wiki/Working-with-stylesheets) guide.

### Logos
