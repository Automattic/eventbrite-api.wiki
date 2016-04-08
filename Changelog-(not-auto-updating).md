= 1.0.10 - October 7, 2015 =
* Fix bug from when `Eventbrite_Query` args conflict with the loading URL.
* Fix bugs involving organizer events not owned by the user.
* Add filters for transient names and API responses.
* Fix PHP warnings when certain ticket information is not available.

= 1.0.9 - October 4, 2015 =
* Increase timeout for Eventbrite API calls.
* Add a filter for expansions.

= 1.0.8 - August 18, 2015 =
* Fix bug where Eventbrite would not load for logged-in users, other than the user that created the Eventbrite connection.

= 1.0.7 - August 9, 2015 =
* Add support for the `nopaging` query parameter (props @otterly).
* Add support for the `category_id`, `subcategory_id`, and `format_id` query parameters (props @moust).

= 1.0.6 - August 2, 2015 =
* Avoid caching and filtering on invalid API responses.
* Improve rewrite rules flushing on page saves and template changes.

= 1.0.5 - April 23, 2015 =
* Add expansions, to handle breaking changes to the API planned for May 13, 2015.

= 1.0.4 - April 2, 2015 =
* Update to logo handling; Eventbrite announced a sudden breaking change to happen April 7th, 2015.
* Fix bug affecting detection of logos in events.

= 1.0.3 - January 31, 2015 =
* Display Edit link only if user is logged in with appropriate capabilities.
* Only output event logo markup if one exists. Corrects broken image icon in Firefox.

= 1.0.2 - January 21, 2015 =
* Add filter for transient expiry.

= 1.0.1 - December 12, 2014 =
* Add an anonymous referral code to OAuth connections so Eventbrite can gauge adoption on WordPress.

= 1.0 - December 1, 2014 =
* Initial release.