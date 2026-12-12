<table width="100%">
	<tr>
		<td align="left" width="70">
			<strong>Mercator</strong><br />
			WordPress multisite domain mapping for the modern era.
		</td>
		<td align="right" width="20%">
			<a href="https://travis-ci.org/humanmade/Mercator">
				<img src="https://travis-ci.org/humanmade/Mercator.svg?branch=master" alt="Build status">
			</a>
			<a href="http://codecov.io/github/humanmade/Mercator?branch=master">
				<img src="http://codecov.io/github/humanmade/Mercator/coverage.svg?branch=master" alt="Coverage via codecov.io" />
			</a>
		</td>
	</tr>
	<tr>
		<td>
			A <strong><a href="https://hmn.md/">Human Made</a></strong> project. Maintained by @rmccue.
		</td>
		<td align="center">
			<img src="https://hmn.md/content/themes/hmnmd/assets/images/hm-logo.svg" width="100" />
		</td>
	</tr>
</table>

Mercator is a domain mapping plugin for the New World. Using new features
included with WordPress 3.9 and later, Mercator builds on the new multisite
features and abilities to improve your world.

Stop using outdated practices, and start making sense.

## Requirements
Mercator requires WordPress 3.9 or newer for the new sunrise processes. Mercator
also requires PHP 5.3+ due to the use of namespaced code.

## What is Domain Mapping?
When setting up a Multisite install, the network is configured to create sites either as subdomains of the root site (e.g. `subsite.network.com`) or subfolders (e.g. `network.com/subsite`).

Domain Mapping is the process of mapping any arbitrary domain (called an alias) to load a site. If an alias of `arbitrarydomain.com` is set for the site `network.com/subsite`, the site and wp-admin interface can be accessed over either the alias or the original URL.

Internally, Mercator looks at a request's domain and informs WordPress [what set of tables to use](https://www.youtube.com/watch?t=249&v=3evwb1SiaBY#t=5m42s). User authentication cookies are set for all domains in the network, so a user logs in on one site and is authenticated across all.

## Do I Need Mercator?

WordPress core can serve a multisite site from a custom domain: change the
site's URL in Network Admin and core routes requests for that domain to the
site. If each of your sites only ever needs one domain, and your users only
ever log in on that domain, core alone may be enough and you may not need
Mercator.

Mercator is for the cases core does not cover:

* **Multiple domains per site.** A site can have several aliases, not just
  one URL. The site (and wp-admin) stays reachable on its original
  subdomain/subfolder URL as well as on every active alias, and any alias can
  be marked as the primary domain. Aliases are managed from the Network
  Admin site edit screen, and can be activated or deactivated without
  changing the site's URL — so a domain can be prepared and tested before it
  goes live, and removed again without making the site unreachable.
* **Authentication across domains.** Browsers scope cookies to a domain, so
  with plain core domain mapping a user logged in on one site's domain is not
  logged in on another site's mapped domain. Mercator handles auth cookies
  for mapped domains and provides single sign-on, so a user logs in once and
  is authenticated across the network's domains.
* **Multiple networks.** Mercator can map domains to sites across multiple
  networks in a multi-network install, not just within a single network.

If none of those apply — one domain per site, no cross-domain logins, a
single network — you probably don't need this plugin.

## Installation
Mercator must be loaded during sunrise.

We recommend dropping Mercator's directory into your `mu-plugins` directory. You may need to rename the folder from `Mercator-master` to `mercator`.

Then create a `wp-content/sunrise.php` file with the following:

```php
<?php
// Default mu-plugins directory if you haven't set it
defined( 'WPMU_PLUGIN_DIR' ) or define( 'WPMU_PLUGIN_DIR', WP_CONTENT_DIR . '/mu-plugins' );

require WPMU_PLUGIN_DIR . '/mercator/mercator.php';

```

Additionally, in order for `sunrise.php` to be loaded, you must add the following to your `wp-config.php`:

```
define('SUNRISE', true);
```

Aliases are created in the Network Admin > Sites > Edit Site screen.

DNS for mapped domains must be configured for the domain to point to the WordPress
installation, as well as configuring the web server to route requests for the
domain to the WordPress application.

## Upgrading from WPMU Domain Mapping
This plugin is a complete replacement for WPMU Domain Mapping. The database
structure is fully compatible.

Note that if you have Domain Mapping code in your sunrise, you should remove
this and replace it with the recommended sunrise code above. Mercator hooks in
to WordPress' internal site mapping code rather than replacing it, unlike Domain
Mapping.

## License
Mercator is licensed under the GPLv2 or later.

## Credits
Created by Human Made for high volume and large-scale sites, such as [Happytables](http://happytables.com/). We run Mercator on sites with millions of monthly page views, and thousands of sites.

Written and maintained by [Ryan McCue](https://github.com/rmccue). Thanks to all our [contributors](https://github.com/humanmade/Mercator/graphs/contributors).

Mercator builds on concepts from [WPMU Domain Mapping][], written by Donncha O'Caoimh, Ron Rennick, and contributors.

Mercator relies on WordPress core, building on core functionality added in [WP27003][]. Thanks to all involved in the overhaul, including Andrew Nacin and Jeremy Felt.

[WPMU Domain Mapping]: http://wordpress.org/plugins/wordpress-mu-domain-mapping/
[WP27003]: https://core.trac.wordpress.org/ticket/27003

Interested in joining in on the fun? [Join us, and become human!](https://hmn.md/is/hiring/)
