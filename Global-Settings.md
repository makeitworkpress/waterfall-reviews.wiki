The settings page for Waterfall Reviews is added to the Waterfall settings page, usually found here:
https://www.yourdomain.com/wp-admin/options.php?page=waterfall_options

Obviously, swap yourdomain.com for the domain you are using.

## Available Options
The following options are added in three tabs:
* Review settings: allows to set the rating style, microdata, maximum rating value and the currency used. Also allows how to process the calculation or rating and how visitors can influence ratings.
* Review Criteria: allows to add review criteria. By these criteria, you can rate something you review. Upon saving these criteria, you can add custom fields to any of the criteria here. These custom fields will then show up when adding a new review.
* Review Properties: allows to add custom fields to reviews here. You can then use these fields to add any custom property to a review, which also can be displayed on the front-end.

## Retrieving Options
If you are developing and need to access the array of options, they can be accessed in the following way. This will also load all other theme options.

```php
$options = get_option('waterfall_options');
```

