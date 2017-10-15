With our views especially made for [iframes](https://en.wikipedia.org/wiki/HTML_element#Frames) you can easily embed Openki into your own webpage.

For now we have the following views:
- [Courselist](https://github.com/Openki/Openki/wiki/Frames#courselist) (a list of courses)
- [Propose](https://github.com/Openki/Openki/wiki/Frames#propose) (directly propose a course on Openki)
- [Calendar](https://github.com/Openki/Openki/wiki/Frames#calendar) (a list of events grouped by date)
- [Schedule](https://github.com/Openki/Openki/wiki/Frames#schedule) (a classic timetable-like overview of events)
- [Events](https://github.com/Openki/Openki/wiki/Frames#events) (event boxes)
- [Week](https://github.com/Openki/Openki/wiki/Frames#week) (event boxes grouped by date)

## Filters and other options
With every frame you can use the filters and options described [here](https://github.com/Openki/Openki/wiki/Queries) to define what exactly you want to be shown.

Additionally there's special options for some of the frame views which you can find below in the respective section.

# Courselist
`openki.net/frame/courselist`

A simple list of courses, useful for sidebars etc. Clicking on a course shows the course description and a link to the course details page on openki.net

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

### Style
In order to make the embedded course list blend in nicely with your webpage you can choose a custom set of colors and set the font size. As for the colors there are general and more specific color rules which can be set overwriting the others, so you can extensively customize the look of your list.

For all color options the value is in hex notation (3 or 6 digits) e.g. `3f3` or `33ff33`

#### Background color
- Param: `bgcolor`
- Example: `openki.net/frame/courselist/?bgcolor=3f3e8e`

#### Text color
- Param: `color`
- Example: `openki.net/frame/courselist/?color=3f3e8e`

#### Item background color
- Param: `itembg`
- Example: `openki.net/frame/courselist/?itembg=3f3e8e`

#### Item text color
- Param: `itemcolor`
- Example: `openki.net/frame/courselist/?itemcolor=3f3e8e`

#### Link color
- Param: `linkcolor`
- Example: `openki.net/frame/courselist/?linkcolor=3f3e8e`

#### Region tag background color
- Param: `regionbg`
- Example: `openki.net/frame/courselist/?regionbg=3f3e8e`

#### Region tag text color
- Param: `regioncolor`
- Example: `openki.net/frame/courselist/?regioncolor=3f3e8e`

#### Font size
- Param: `fontsize`
- Value: Size in `px` e.g. `24`
- Example: `openki.net/frame/courselist/?fontsize=19`

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Courselist"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/courselist/?group=90aa41f3&bgcolor=000"
    width="1000"
    height="860"
    frameborder="0">
</iframe>
```
</details>

# Propose
`openki.net/frame/propose`

Course proposal form to directly propose a course on Openki from your website.

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Course Propose"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/propose/?group=90aa41f3&region=4Je2iee208aLHS1Km&lg=de"
    width="1000"
    height="860"
    frameborder="0">
</iframe>
```
</details>

# Calendar
`openki.net/frame/calendar`

A simple list of upcoming events grouped by date, useful for sidebars etc. Clicking on an event shows the event details and a link to the event details page on openki.net

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

### Style
The same style options as described [here](https://github.com/Openki/Openki/wiki/Frames/#style) for the courselist can be used for the calendar frame too.

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Calendar"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/calendar/?group=90aa41f3&lg=de"
    width="1000"
    height="860"
    frameborder="0">
</iframe>
```
</details>

## Screenshot:
<details>
<summary>Click here to show the screenshot</summary>

![bildschirmfoto vom 2017-02-02 03 33 41](https://cloud.githubusercontent.com/assets/4281072/22535029/7e20cd1a-e8f8-11e6-964a-836ea34628e6.png)
</details>

# Schedule
`openki.net/frame/schedule`

A classic and colorful timetable-like overview of events. Clicking on one of the events opens a new tab with the event details page on openki.net

Events are shown without dates if they take place in start-week and in any of the 3 following ones. if they start in one of the next 3 weeks they are shown with `start:<date>` if they appear only once they appear with `<date>` only.

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

#### Startday
- Param: `start`
- Value: `YYYY-MM-DD`
- Default: First day of current week (depending on locale)
- Example: `openki.net/frame/schedule/?start=2038-02-03`

#### Time interval
- Param: `interval`
- Value: Time in minutes
- Default: `60`
- Example: `openki.net/frame/schedule/?interval=120`

#### Custom Time separators
- Param: `sep`
- Value: Time(s) at which separators should be displayed as `HHMM`. Multiple values are accepted.
- Default: None
- Example: `openki.net/frame/schedule/?sep=8,1230,14,1715`

Events that start later than a (automatic or manual) separator are shown with `<starttime>`.

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Schedule"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/schedule/?sep=1030,14,17,18,19&group=90aa41f3&lg=de"
    width="1000"
    height="860"
    frameborder="0">
  <p>
    Your browser can't display iframes. In order to check the Schedule use this link: 
    <a href="https://openki.net/frame/schedule/?sep=1030,14,17,18,19&group=90aa41f3&lg=de">Schedule</a>
  </p>
</iframe>
```
</details>

## Screenshot:
<details>
<summary>Click here to show the screenshot</summary>

![schedule2016-09-05](https://cloud.githubusercontent.com/assets/4281072/18257467/33e7fb28-73c4-11e6-8e45-c87c9f593964.png)
</details>

# Events
`openki.net/frame/events`

A simple list of upcoming events as event boxes. Clicking on an event opens a new tab with the event details page on openki.net

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

#### Number of shown events
- Param: `count`
- Value: Number of events to be shown
- Default: `6`
- Example: `openki.net/frame/events/?count=20`

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Events"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/events/?group=90aa41f3&count=15"
    width="1000"
    height="860"
    frameborder="0">
</iframe>
```
</details>

## Screenshot:
<details>
<summary>Click here to show the screenshot</summary>

![iframe_bfa_2016-06-04](https://cloud.githubusercontent.com/assets/4281072/16436149/b78c86ba-3d9b-11e6-8721-141a3ab52e4f.png)
</details>

# Week
`openki.net/frame/week`

A simple list of upcoming events as event boxes grouped by day. Clicking on an event opens a new tab with the event details page on openki.net

## Options and filters
For general options and filters which can be used for all the frames see [here](https://github.com/Openki/Openki/wiki/Queries).

## Embed code example:
<details>
  <summary>Click here to show the code snippet</summary>

```html
<iframe
    name="Openki Week"
    scrolling="yes"
    seamless=""
    src="https://openki.net/frame/week/?group=90aa41f3"
    width="1000"
    height="860"
    frameborder="0">
</iframe>
```
</details>

