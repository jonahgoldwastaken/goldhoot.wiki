# Break the web 💔

In this assignment I'll be looking at 2 browser technologies, JavaScript and Mouse/Trackpad support, and research what may happen when this technology is disabled.

## Index

- [Sites tested](#sites-tested)
- [JavaScript](#javascript)
- [Mouse and Trackpad](#mouse-and-trackpad)
- [Sources](#sources)

## Sites tested

- [NDSM][ndsm]: The site of the NDSM foundation keeping the wharf (and my neighbourhood) busting with activity.
- [Ferry Seksie Barbier][ferry-seksie]: A local barbershop I'm a regular at.

## JavaScript

Let's start with JavaScript, as a lot of modern web runs and depends on it. When you disable it, a lot of the web breaks. Some people do this on purpose because, for example, they dislike the way the modern web behaves, while others disable it or have it disabled for them because there is no other way to go about it.

This means that, if your target demographic does depend on a lack of need for JavaScript, you need to be able to server your websites/services to those people without it.

### Possible issues

In the general web, these issues may arise while disabling JavaScript:

- Web applications don't work at all: Google Docs, GMail, YouTube, Figma, Miro, Discord etc.
- Dynamic and real time layouts become static pages with "next" buttons, hampering seamless user experience.
- Single-Page Applications won't render, instead opting for the standard "You need JavaScript to run this app" message.
- Seamless page transitions will not work on heavily designed sites like portfolios or digital art pieces.
- Dynamic overlays, like modals, won't work inline and need a page refresh to open.
- (More of a pro actually) No dynamic ads and user tracking unless cookies are already placed.
- Some content is harder to reach like graphics, images, videos, maps, etc.

### How to toggle JS

Browsers based on Chromium 59 or above have a built-in feature that enables users to disable JavaScript globally or per webpage.

Safari has had the feature to globally turn of JavaScript since at least [since 2011][source-7], albeit in the Developer options. Over the more recent years it has added this functionality to the "Safety" tab in Safari's settings. You cannot disable it per website however, and there are no extensions that allow this behavior either.

Firefox hides the disable JS function behind its `about:config` flags, meaning you cannot change it in the regular settings. [NoScript][noscript] is a well-known extension that enables this feature with an extensive interface. It's available for Chromium-based browsers as well!

### Testing

#### [NDSM][ndsm]

<figure>
  <img alt="The NDSM.nl homepage" src="assets/ndsm_before.png" />
  <figcaption>The NDSM.nl homepage with JavaScript</figcaption>
</figure>

The NDSM.nl homepage sports a two-column layout who's sizes can be changed by dragging the handle in the middle of the page. On the left sits the newest article posted on the blog, and to the right sits a map focused on the wharf, where current events would be pinned if there were any.

Now let's see how it looks without JavaScript:

<figure>
  <img alt="The NDSM.nl homepage" src="assets/ndsm_after.png" />
  <figcaption>The NDSM.nl homepage without JavaScript</figcaption>
</figure>

It works! Sort of... The column handle is gone, so no more dragging pleasure. The article image still works and is clickable. The little button in the bottom right corner still shows how many events are happening right now and you can still click on it, as its default behaviour is directly linking to the page with the events list.

The map is of course gone, and the search button and the menu bar up at the top also don't seem to work anymore. Seems like the creators of the site only made sure they work with JS enabled.

A lot of the basic functionality of this site is dependent on JS it seems, while some components could easily be built up differently to work in all stages of progressive enhancement.

#### [Ferry Seksie][ferry-seksie]

<figure>
  <img alt="The ferryseksiebarbier.com homepage" src="assets/fs_before.png" />
  <figcaption>The ferryseksiebarbier.com homepage with JavaScript</figcaption>
</figure>

<figure>
  <video src='assets/fs_bookflow_before.mov' autoplay muted loop style="width: 100%"></video>
  <figcaption>The appointment booking flow, which has a lot of interactive components</figcaption>
</figure>

The website of barbershop Ferry Seksie has a booking flow that probably is fully dependant on JavaScript. I'm curious to see what will happen when I disable JavaScript. 

<figure>
  <video src='assets/fs_bookflow_after.mov' autoplay muted loop style="width: 100%"></video>
  <figcaption>The appointment booking flow, completely unusable without JS</figcaption>
</figure>

The dependance on JavaScript for this site is enormous. The booking flow flat-out doesn't work, the header is completely scrambled, the images on all the pages are blurry because they are loaded after the page has loaded in. It's preposterous, and I don't think this is a good advertisement for Wix.

### Possible fixes

#### [NDSM][ndsm]

For the homepage, I'd put the article on full-screen (and ditch the image-only method of displaying it) when there is no JS.

The menu button can become a checkbox that, when checked, opens up the menu with css. And the search bar can be extended at all times, or the button links to a separate search page where users can enter their search queries.

#### [Ferry Seksie][ferry-seksie]

Make all images load immediately, except for when JavaScript is disabled. Link the buttons to a static form where the booking flow can be completed page-by-page with static form inputs and a server holding the current state when switching steps.<sub style="font-size: 6px"> Also don't use Wix.</sub>

## Mouse and Trackpad

For many their primary way of interacting with the web, for some tools they avoid like the plague. Not everyone is gifted with fine motor functions, an unstrained wrist or the vision to see what their mouse is pointing at.

It's very important to accommodate these people if they are potential visitors, as there are many issues that can arise very easily.

There is [large and standardised support][source-11] for keyboard navigation in browsers, so it's not that big of a hassle to implement and test proper keyboard navigation onto your site.

### Potential Issues

- Unexpected behaviour due to unlabelled items that can be selected with a keyboard.
- Scrambled content hierarchy disorienting users (e.g. main content before navigation in the DOM).
- Core or important functionality being held at arms length because the item cannot be focussed with a keyboard.
- Parts of a website becoming inaccessible because of anchors without an href, making it unaccessible with keyboard navigation.
- Important elements are hidden behind a dropdown or a tab that isn't accessible.

### How to test keyboard navigation

You can of course use your keyboard in every browser by just starting to use it. But there are some ways to extend the (testing) experience. [ChromeLens](https://github.com/chromelens/chromelens) is a self-described "Google Chrome extension that provides a suite of tools to help with web accessibility development". One of these tools is their "Tab-tracker", which tracks the path you take when using a keyboard to navigate the current website. It draws a line from element to element that has been in focus, giving you a clear view of what keyboard users are missing out on in terms of content or possible throughput.

For the other browsers there are [a lot of tools][source-12] that can help you with accessibility in general; keyboard access included.

### Testing

#### [NDSM][ndsm]

<figure>
  <img src="assets/ndsm_trace.png" alt="ndsm.nl homepage with tab trace" />
  <figcaption>The NDSM.nl homepage, the red trace shows the path the focus state does over the page</figcaption>
</figure>

As you can see, the tab order is literally all over the place. You leave the viewport multiple times, meaning you have no idea where your cursor is going. You at least go through all visible links and buttons in the navigation bar in order, but that seems to be the only redeeming quality about the way this website handles tabbing.

With [dead link checker][dlc] found on [Accessible Metrics][source-12], there is at least a little hope. All important links seem to work, the ones that are on the page. This means that every link is tab-able, which also explains why the tab-trace goes offscreen as the hamburger menu stays there until it's opened.

#### [Ferry Seksie][ferry-seksie]

<figure>
  <img src="assets/fs_trace.png" alt="ferryseksiebarbier.com homepage with tab trace" />
  <figcaption>The ferryseksiebarbier.com homepage, the red trace shows the path the focus state does over the page</figcaption>
</figure>

The Ferry Seksie website follows all links and inputs in the correct order. Some links are not visible, as the images used in them are set as background images. The three tab points underneath the contact info are social media links, and the one to the lower right of the submit button is a Google Maps iframe showing the location of the barber shop. I'm impressed by this website's navigation bar, because even the dropdown items under "Ferry Seksie Goods" are tab-able. All available content is thus tab-able and accessible on this website.

Running the [dead link checker][dlc] on this website, it shows that all links, except for two seemingly unnecessary ones are working. This is good news, as it shows the barber has (unintentionally) made sure everything on the website  is accessible by keyboard.

### Possible fixes

#### [NDSM][ndsm]

A proper content hierarchy revision is required, making sure that all HTML elements are placed correctly and all headings are cascading correctly. The hamburger menu needs to come into view when an element is focussed within. With some elements, it's not really clear if you're focussing it. The article for example has no focus state whatsoever, as it's a link with a background image.

#### [Ferry Seksie][ferry-seksie]

The images used in social links should be put into image tags. Apart from that the content seems to be in good order, and keyboard interaction works just fine. You can clearly see what you're focussing on as well, which really adds to the experience.

## Sources

[I Turned Off JavaScript for a Whole Week and It Was Glorious by Klint Finley for Wired, 11 October 2015][source-1]

[What Is NoScript, and Should You Use It to Disable JavaScript? by Chriss Hoffman for HowToGeek, 21 November 2017][source-2]

[Why do people disable JavaScript? Asked by Jiew Meng on StackExchange, 14 December 2010][source-3]

[8 sites that work just fine without JS, thank you by Ezequiel Bruni on Webdesigner Depot, 17 January 2018][source-4]

[The Pros and Cons of Disabling JavaScript on Your Browser by Ralph Peterson, 21 June 2020][source-5]

[Should Users be Permitted to Disable JavaScript? By Craig Buckler for SitePoint, 3 July 2017][source-6]

[Quickly enable or disable JavaScript in Safari, by T. Luoma, 5 January 2011][source-7]

[I Used The Web For A Day With Just A Keyboard by Chris Ashton for Smashing Magazine, 4 July 2018][source-8]

[Using Keyboard-only Navigation, for Web Accessibility by Joseph C. Dolson for PracticalEcommerce][source-9]

[6 Fast Ways to Browse the Web Without a Mouse by Jordan Gloor for MakeUseOf, 28 November 2020][source-10]

[How to implement websites that are ready for keyboard only usage on Accessibility Developer Guide, 30 May 2018][source-11]

[The 25 Best Free Accessibility Tools to Test Your Site on Accessible Metrics, 18 November 2019][source-12]

[noscript]: https://noscript.net
[dlc]: https://www.deadlinkchecker.com

[ndsm]: http://www.ndsm.nl
[ferry-seksie]: https://www.ferryseksiebarbier.com

[source-1]: https://www.wired.com/2015/11/i-turned-off-javascript-for-a-whole-week-and-it-was-glorious/
[source-2]: https://www.howtogeek.com/138865/htg-explains-should-you-disable-javascript/
[source-3]: https://softwareengineering.stackexchange.com/questions/26179/why-do-people-disable-javascript
[source-4]: https://www.webdesignerdepot.com/2018/01/8-sites-that-work-just-fine-without-js-thank-you/
[source-5]: https://anonymania.com/disabling-javascript-browser-cons-pros/
[source-6]: https://www.sitepoint.com/disable-javascript-option/
[source-7]: https://www.engadget.com/2011-01-04-quickly-enable-or-disable-javascript-in-safari.html
[source-8]: https://www.smashingmagazine.com/2018/07/web-with-just-a-keyboard/
[source-9]: https://www.practicalecommerce.com/Using-Keyboard-only-Navigation-for-Web-Accessibility
[source-10]: https://www.makeuseof.com/browse-the-web-without-a-mouse/
[source-11]: https://www.accessibility-developer-guide.com/knowledge/keyboard-only/how-to-implement/
[source-12]: https://www.accessiblemetrics.com/blog/7-web-accessibility-testing-tools-for-every-need/