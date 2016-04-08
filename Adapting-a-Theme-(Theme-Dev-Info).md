## I'm a theme developer; how can I make my theme Eventbrite-optimized? ##

***


**Quick route:**

Add this to functions.php:

    add_theme_support( 'eventbrite' );

Then add these files to your theme and customise the content with these handy [[functions]] :

/eventbrite/eventbrite-index.php
/eventbrite/eventbrite-single.php


***


Assuming your theme is based on [Underscores](http://underscores.me/), most of the work is already done for you. Just load the theme, and compare your markup to that of the plugin's [included templates](https://github.com/Automattic/eventbrite-api/tree/master/tmpl). Make your own copies, adjusting the markup as needed, and then assign your templates in an `add_theme_support` call. Most themes can be done in under ten minutes. More details can be found at the [Eventbrite API GitHub repo](https://github.com/Automattic/eventbrite-api/).

= What Eventbrite endpoints are supported? =

The following endpoints are currently supported, with more on the way. Open an issue on GitHub to request support for others.

* `user_owned_events`: [Eventbrite documentation](http://developer.eventbrite.com/docs/user-owned-events/).
* `event_details`: [Eventbrite documentation](http://developer.eventbrite.com/docs/event-details/).
* `event_search`: [Eventbrite documentation](http://developer.eventbrite.com/docs/event-search/).

= Where can I get detailed documentation for working with the plugin? =

All development for Eventbrite API plugin is done through the [GitHub repo](https://github.com/Automattic/eventbrite-api/), and detailed documentation can be found on the repo's [GitHub page](http://automattic.github.io/eventbrite-api/developers.html).