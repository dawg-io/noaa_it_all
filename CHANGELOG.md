# Changelog

All notable changes to NOAA It All for Home Assistant will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.12.1]

### Fixed
- **Surf Height no longer shows a stopped buoy's last reading as current.** NDBC keeps the last
  readings of a buoy that stopped reporting for weeks, and Surf Height showed the newest one
  whatever its age: Corpus Christi's buoy, 42092, stopped on 7 November 2026, and its last height
  still showed in December. A reading more than 6 hours old is now left out, and Surf Height comes
  from the office's Surf Zone Forecast until the buoy reports again. `wave_height_source` is in its
  attributes only while the height is the buoy's. The log says so once, not on every update.
- **Surf Height from the forecast is today's.** Forecasts that say "Around 3 feet", "1 foot or
  less" or "15 to 19 ft", or give a height for each side of the coast, weren't understood, so it
  showed a later day's height, or none. It now reads the first height in the forecast, and is
  `unknown` when that one can't be read. This applies to every office whose buoy isn't reporting.
- **The log no longer has your location at info level.** Looking up the weather stations and the
  forecast logged your coordinates, or the forecast grid square they're in. Those lines are now
  logged only at debug level.

Going back to 0.12.0 needs nothing else.

## [0.12.0]

### Added
- **Forecast precipitation amounts.** The weather entity's daily and hourly forecasts have NWS's
  forecast precipitation, `precipitation`, so the Weather Forecast card and `weather.get_forecasts`
  show how much rain to expect, not only its chance. It's the liquid equivalent, melted snow
  included, from the gridpoint data Cloud Cover already fetches, so there's no extra request.
  Today's entry has the amount from now to midnight, and the other days the whole day. NWS
  forecasts amounts about three days out; a day or hour beyond that, or only partly covered, has
  no amount rather than 0, and so does every entry while the gridpoint data can't be fetched. It
  shows in inches unless you pick millimeters in the entity's settings.
- **Snowfall Forecast sensor**, `sensor.noaa_{office}_weather_snowfall_forecast`, on the Weather
  device: NWS's forecast depth of new snow over the next 24 hours, from the same gridpoint data, so
  no extra request either. Its `days` attribute has each date's snow and ice accumulation, today's
  from now to midnight, and `ice_next_24h` the ice over the next 24 hours. It shows in inches
  unless you pick millimeters or centimeters in its settings, and the attributes follow that unit.
  As with the forecast amounts, 24 hours or a day the forecast doesn't fully cover has no amount
  rather than 0, and the sensor is unavailable while the gridpoint data can't be fetched.

Going back to 0.11.2: the forecasts have no amounts, and the Snowfall Forecast sensor shows as
unavailable until you delete it under Settings → Devices & services → Entities.

## [0.11.2]

### Changed
- **HACS shows a download count.** Each release has a `noaa_it_all.zip` of the integration, which
  HACS now installs from instead of the source code. Its Downloads column shows how many times the
  latest release's zip was downloaded, and the README's Downloads badge counts every release's zip.
  A manual install can use the zip too. The integration itself is unchanged. HACS no longer offers
  to install the `main` branch, since it has no zip; install a release instead. Going back to 0.11.1
  in HACS needs that release to have the zip too, which it gets before 0.11.2 is released.

## [0.11.1]

### Changed
- **US customary units in any Home Assistant.** The observation sensors, Water Temperature, Surf
  Height and the weather entity show °F, mph, inHg, miles and feet even in a metric Home Assistant.
  For a metric unit, pick it in the entity's settings; it stays after a restart, whatever the unit
  system. A US customary install shows the sensors in the same units and decimals as before. In a
  metric install, sensors added under 0.10.3 or 0.11.0 keep the metric units they show until you
  pick others, or change the unit system with its option to update existing entities, which sets
  them to US customary; a weather entity added before keeps following the unit system. Without
  that option, a temperature sensor added before 0.11.1, Water Temperature included, shows the
  new system's unit after a unit-system change, until the next restart.

### Fixed
- **Water Temperature and Surf Height can be shown in °C and m.** They had no device class, so
  Home Assistant couldn't convert them. They stay in °F and ft unless you pick another unit in
  their settings. A converted state has every decimal of the conversion, so a template that
  prints one needs `rounded=True`.
- **The weather entity's current conditions match the observation sensors in metric units.** It
  converted NWS's metric observations to °F, inHg, mph and miles and rounded them, and Home
  Assistant then converted them back, so the weather card could show 1018.29 hPa next to a
  Barometric Pressure of 1018.3 hPa. It now reports NWS's values as they are, and converts the
  forecast, which NWS gives in °F and mph, to °C and km/h; Home Assistant converts both once, to
  the units it shows. In US customary units the pressure is as before. A temperature is now rounded
  to whole °F once, from NWS's value, so about one reading in 25 shows 1 °F off from before: the
  correctly rounded one. Wind speed and visibility have Home Assistant's two decimals, such as
  5.75 mph rather than 5.7.
- **Aurora Next Time skips daylight.** It named the next 3-hour period in SWPC's Kp forecast with
  enough Kp even in the middle of the day, such as 10 AM in Duluth. Now only the part of a period
  that is dark at your location counts: the Sun at least 12° below the horizon, from nautical dusk
  to dawn. A period that gets dark partway through gives the time of nightfall, to the minute, such
  as 7:29 PM in Duluth, and one in daylight is skipped. Where it doesn't get that dark, as in
  Fairbanks in June, it reads `unknown`.
- **Space weather is fetched faster, and fetched again when SWPC's response isn't JSON.** The four
  SWPC feeds were fetched one after another, so a slow SWPC could hold up adding a Space entry for
  two minutes; they are now fetched together. A feed whose response doesn't parse, which SWPC
  served twice in one day while 0.10.3 was tested, or is empty or cut off, is fetched once more
  two seconds later, rather than its entities reading `unknown` until the next update ten minutes
  on. A feed that still fails reads `unknown`, as before, and the log names the cause of a timeout.
- **A unit no longer changes at a restart.** After the unit system was changed with its option to
  update existing entities, the observation sensors went back at the next restart to the units
  they had before, such as Temperature in °F in a metric Home Assistant. Home Assistant now stores
  the unit at such a change, US customary unless one is picked in the sensor's settings, so a
  restart keeps it. A sensor that already went back keeps that unit until you pick one in its
  settings.

Going back to 0.11.0 needs nothing removed first. The sensors and the weather entity keep the
units they show, except Water Temperature and Surf Height, which show °F and ft again whatever
unit was picked for them, so their history then mixes the two.

## [0.11.0]

### Added
- **Pick the marine zone from a list.** **Add entry → Nearshore marine forecast** now asks for the
  lake, then lists that lake's zones, so the zone ID no longer has to be looked up. With a Home zone
  set, lakes and zones are listed nearest first with their distance, such as
  `LMZ741 - Wilmette Harbor to Northerly Island IL (5.9 mi)`, and the nearest zone not yet added is
  pre-selected; zones that already have an entry are marked **already added**. **Other zone: enter
  its ID** keeps the old text box for a zone the list doesn't have. The list holds the 84 zones in
  the 11 Great Lakes offices' Nearshore Marine Forecasts, generated from NWS by
  `scripts/build_marine_zones.py`. Setup still checks the zone with NWS before adding it.
- **A Hazard sensor for each marine zone.** `sensor.noaa_{zone}_marine_hazard` is the most severe
  NWS advisory or warning in effect for the zone, such as `Small Craft Advisory` or `Gale Warning`,
  or `None`. It reads the zone's active NWS alerts, so it changes within minutes of NWS issuing,
  extending or cancelling one, rather than when the forecast is next issued. Its `hazards` attribute
  lists everything in effect with NWS's headline, start and end; `upcoming` lists advisories and
  warnings issued but not yet started, and `watches` lists watches, which never set the state.
  Alerts NWS has cancelled or replaced are left out, even while NWS still lists them as active. It
  is unavailable when the alerts can't be fetched, never `None`. Existing marine entries get it
  after updating; their Period and Forecast sensors are unchanged.

Going back to 0.10.x leaves the Hazard sensor unavailable; delete it under **Settings → Entities**.
Marine entries keep working.

## [0.10.3]

### Fixed
- **The daily forecast no longer lists today twice between midnight and 6 AM.** After midnight,
  NWS starts its forecast with an Overnight period, which got an entry of its own for today, with
  the current temperature as its high, before the entry for Today. Each date now has one entry,
  from its day and the night after it. The current temperature is no longer shown as a forecast
  high: in the evening, today's entry has only tonight's low, so a template reading its
  `temperature` gets nothing.
- **No deprecation warning about `device_registry.async_get_device` at startup.** Home Assistant
  2026.9 and later warned that the integration looks devices up in a way that stops working in
  2027.8, as does moving a device between entries when upgrading from an older release. It now
  uses the newer device registry calls where Home Assistant has them, from 2026.8, and the older
  ones before that, so 2026.3 is still the minimum.
- **The observation sensors follow Home Assistant's unit system.** Temperature, Feels Like,
  Dewpoint, Wind Speed, Barometric Pressure and Visibility were always in °F, mph, inHg and miles,
  even in a metric Home Assistant, whose weather entity showed °C, km/h and hPa. They now report
  NWS's metric values and Home Assistant converts them. A US customary install shows the same units
  and decimals as before. In a metric one, these sensors added from now on show °C, km/h, hPa and
  km. Ones you already have keep the units they had, as Home Assistant keeps an existing sensor's
  unit; pick another in the entity's settings. Changing the unit system, with its option to update
  existing entities, converts them too. These sensors keep no long-term statistics, so no
  statistics repair comes up. Their state now has every decimal of Home Assistant's conversion,
  such as `71.96000000000001` for 22.2 °C, and is only rounded for display: a template that prints
  one, such as `states('sensor.noaa_ilm_weather_temperature')`, needs `rounded=True` to get `72.0`.
- **Solar Radiation Storm Alerts counts only solar radiation storms in effect.** It counted every
  SWPC product that mentioned a coronal mass ejection or solar radiation, and every Type IV radio
  emission and electron flux alert, however old: on 2026-10-14 it read 14, with no radiation storm
  at all. It now counts SWPC's solar radiation storm (S1–S5) warnings until they expire or are
  cancelled, and its alerts until SWPC issues the event's summary, one at most for each of S1 to
  S4. If the alerts can't be fetched it reads `unknown`, not 0. In the `alerts` attribute, a
  warning's `begin_time` and `end_time` are the times it is valid for, and `scale` is the one SWPC
  states.
- **Aurora Next Time comes from SWPC's Kp forecast.** It was a guess from the current Kp, counted
  from the time of each update (half an hour, 6 hours or about a day away), so the time never
  arrived. It is now the start of the next 3-hour period in SWPC's 3-day planetary K-index
  forecast whose Kp reaches the Kp your location needs, and `unknown` when none does or the
  forecast can't be fetched. It is a timestamp sensor, so its state is an ISO time, such as
  `2026-10-14T09:00:00+00:00`, rather than `2026-10-15 00:06 UTC`, and cards show how soon it is.
  Its `conditions` and `confidence` attributes are gone; `predicted_kp` and `required_kp` are new.
- **Geomagnetic Storm shows the newest Dst, in nT, to one decimal.** It and Geomagnetic Storm
  Interpretation read the oldest sample in SWPC's feed, which lists the last hour or so oldest
  first, so they were more than an hour behind. Geomagnetic Storm also had no unit and showed every
  decimal, such as `-7.3018999`; it is now in nT, rounded to one decimal, and keeps long-term
  statistics, so its history shows as a graph. Its `timestamp` attribute is the time of that value,
  which SWPC's model gives some 20 to 30 minutes ahead. Both read `unknown` if the newest value is
  over two hours old.

Going back to 0.10.2 needs nothing removed first. Afterwards, **Developer tools → Statistics** lists
Geomagnetic Storm as no longer having a state class; fix it there to delete its statistics.

## [0.10.2]

### Changed
- **The ? on the integration's page opens the documentation site.** Under **Settings → Devices &
  services → NOAA It All**, it opened the GitHub repository.

## [0.10.1]

### Changed
- **The documentation is a website**, at
  [dawg-io.github.io/noaa_it_all](https://dawg-io.github.io/noaa_it_all/), with search, a sidebar,
  and light and dark themes. Its pages are the `docs/` folder in the repository, which reads the
  same on GitHub.
- **The README is a short landing page**: installation, getting started, what each entry gives you,
  and links to the documentation. The setup walkthrough, entity reference, entity naming, example
  automations, scripts and dashboard cards, troubleshooting and data sources moved to the
  documentation unchanged. Links to the README's old sections, and to `CONFIGURATION.md`, now land
  at the top of the README.
- **`CONFIGURATION.md` is gone.** It repeated the README; what only it had is now in the
  documentation.

Nothing in the integration itself changed.

## [0.10.0]

### Added
- **Space for any office.** Space weather, aurora, meteor showers and eclipses are now a
  `NOAA Space` entry of their own, one per forecast office, such as `NOAA Space - Marquette, MI`
  with its `NOAA MQT Space` device. Setting up a location ends by adding its office's Space entry,
  worked out for that location. An office that already has one is marked **already added** and
  shared, and **No space data** adds none. **Add entry** → **Space weather, aurora, meteor
  showers and eclipses** adds Space for another location, such as a cabin up north, with no
  weather entry for it. It's refused for an office that already has a Space entry, and for a
  location NWS doesn't name an office for.

### Changed
- **Space is its own entry.** A weather entry now has only its `NOAA {OFFICE} Weather` device.
  Upgrading moves each weather entry's `NOAA {OFFICE} Space` device into a `NOAA Space` entry for
  its office, at that entry's location, keeping the entity IDs and history. Weather entries in the
  same office share one Space entry. Space entries have nothing to configure, and changing a
  weather entry's location doesn't move its Space entry. Reload the Home Assistant page afterwards
  so the new setup screens show. Going back to 0.9.x afterwards needs the integration removed and
  added again.
- **Some Space entities show the same values in every Space entry.** Space weather is the same
  everywhere, so with more than one Space entry these show the same values in each: Planetary
  K-index and Planetary K-index Rating, Geomagnetic Storm and Geomagnetic Storm Interpretation,
  Solar Radiation Storm Alerts, and the Geoelectric Field and Aurora Forecast images. The aurora,
  meteor shower and eclipse entities are worked out for each entry.

### Fixed
- **A second location in the same office no longer logs an error for each Space entity.** Its
  Space entities had the same unique IDs as the first location's, so on every start Home Assistant
  refused all 20 with a "does not generate unique IDs" error. The two locations now share their
  office's Space entry.

## [0.9.2]

### Fixed
- **Weather observations no longer drop out for a missed reading.** Temperature, humidity and the
  other observation sensors, and the weather entity, kept going `unavailable` or `unknown` for ten
  minutes at a time, leaving gaps in their history. 0.7.2 only covered the nearest station not
  answering. Now:
  - A refresh where every station fails keeps showing the last observation for up to an hour after
    the last successful refresh, as Home Assistant's own NWS integration does, instead of making
    every observation entity unavailable until the next refresh. The outage is logged once, and so
    is its end.
  - A field NWS left empty in the newest observation, such as temperature, humidity or wind, is
    taken from the newest observation in the last two hours that has it, instead of reading
    `unknown`. Each sensor's `timestamp` attribute says when its own value was observed. Wind
    direction, wind chill and heat index come from the same observation as the wind speed or
    temperature they go with, since NWS leaves them empty for variable wind or when they don't
    apply.
- **A station that stops reporting but keeps answering is skipped.** Observations now come from
  the last two hours, so a station with nothing in that time is passed over for the next nearest
  instead of serving its last reading indefinitely. (#42)
- **The forecast discussion's `issue_time` attribute is filled in.** It was always `Unknown`: the
  pattern for the discussion's header, such as `235 PM EDT Tue Oct 13 2026`, left out the month.

### Changed
- **The documentation is up to date, with new screenshots.** The README covers the four kinds of
  entry, has a table of all 54 entities, a table of the surf offices and what each provides, and
  screenshots of setup, each device and each dashboard card example. Every automation, script and
  card example was run in Home Assistant 2026.10 and fixed: four called `tts.google_translate_say`,
  which no longer exists, and they now use the current automation syntax. The minimum Home
  Assistant version is given as 2026.3.0, as `hacs.json` already required.

## [0.9.1]

### Fixed
- **Surf Height reads a reporting buoy again in San Diego, Corpus Christi, Mobile and Miami.** San
  Diego (SGX) used buoy 46235, Imperial Beach Nearshore, which has stopped reporting, so Surf Height
  fell back to the forecast text or stayed unknown, and a warning was logged on every poll. It now
  uses 46232, Point Loma South. Corpus Christi (CRP) and Mobile (MOB) used buoys that NDBC has
  recovered or that stopped reporting, and now use 42092 (Aransas Pass) and 42012 (Orange Beach).
  Miami (MFL) read a buoy 350 NM east of Nassau in the Bahamas, and now uses 41122 (Hollywood
  Beach). Thanks @xpucu for finding the San Diego buoy and tracking down the right one. (#38)
- **Brownsville no longer polls a buoy that's gone.** BRO shared Corpus Christi's recovered buoy,
  and no other buoy nearby reports wave height. A new BRO surf entry doesn't get Surf Height; an
  existing one keeps it and reads it from the forecast text.

## [0.9.0]

### Added
- **Nearshore marine forecasts for the Great Lakes.** **Add entry → Nearshore marine forecast**
  takes an NWS marine zone such as `LMZ741` and adds a `NOAA Marine - <zone name>` entry. Its
  Period sensor is the current forecast period, such as `Rest Of Today`, and its Forecast sensor is
  that period's forecast, with every period and any advisories in its attributes. Both are
  unavailable when the office hasn't issued a forecast in 24 hours. NWS supplies the office and
  name, and setup checks the zone is in that office's Nearshore Marine Forecast. Delete marine
  entries before going back to 0.8.0. Thanks @gjsiii. (#37)

## [0.8.0]

### Added
- **Surf for any coast.** Setting up a location ends by choosing the coastal office whose surf
  forecast you want, nearest first, so an inland location can follow the beach you visit. Each
  office shows its distance, whether it has water temperature and surf height as well as rip
  current risk, and **no forecast this week** when NWS hasn't issued one lately (the Great Lakes
  offices only do in summer). **No surf data** adds none. More beaches can be added on their own
  with **Add entry**.

### Changed
- **Weather, surf and hurricanes are separate entries.** A location is now `NOAA Weather - <office>`
  (forecast, alerts, radar and space), each surf office is `NOAA Surf - <office>`, and the hurricane
  and satellite entities are in `NOAA Hurricane`. Locations that use the same surf office share
  its entry. A location set up as the integration's first entry adds the hurricane entry; delete it
  and nothing adds it back. **Add entry** asks which kind to add. Configure is only on weather
  entries.
- **A new surf entry only has the entities its office has data for.** Water Temperature needs a
  tide station and Surf Height a buoy; an office without one no longer gets an entity stuck at
  unknown.
- **Upgrading splits existing entries once.** Each becomes a weather entry, and its surf and the
  hurricane entities move to their own entries, keeping their entity IDs and history. Every surf
  entity is kept, including ones that read the forecast text where the office has no station.
  Reload the Home Assistant page afterwards so the new setup screens show. Going back to 0.7.x
  afterwards needs the integration removed and added again.

### Fixed
- **Inland locations get their own forecast office.** Setup only listed the 36 coastal offices
  that issue Surf Zone Forecasts, so a location like Las Vegas was offered San Diego or Los Angeles,
  and its forecast discussion, radar and aurora estimates came from there. Setup now asks NWS which
  office covers the location and pre-selects it (VEF for Las Vegas), with its own radar site. The
  coastal offices are still listed, and are all that's offered if NWS can't be reached.
- **Aurora estimates work for any office.** Offices missing from the magnetic latitude table read
  as the equator, so aurora never looked possible. Their magnetic latitude is now worked out from
  the configured location.
- **The weather card's forecast now updates.** New forecasts were never pushed to the card, so it
  kept showing the forecast it loaded with until the dashboard was reloaded.
- **Errors from NWS alerts, cloud cover, the radar timestamp and the forecast discussion say why.**
  A timeout used to be logged with no reason at all. (#43)
- **NWS error messages no longer include coordinates.** Failed requests were logged with the
  request URL, and failed lookups with the latitude and longitude, which for the alerts and
  location lookups is where you are. The status and reason are still logged; the coordinates only
  appear with debug logging.
- **A failed surf zone forecast no longer reads as a safe beach.** When the forecast couldn't be
  fetched, Rip Current Risk showed `Low` and Unsafe to Swim showed `off`, whatever the actual risk.
  Both are now `unknown` until the next successful fetch, and Unsafe to Swim's `risk_level`
  attribute is `Unknown`. Water temperature and surf height from the tide station and buoy still
  update. (#33)
- **A failed hurricane feed no longer reads as quiet.** Hurricane data comes from two feeds, NWS
  watches and warnings and the NHC's active storms. When one failed, its part counted as zero, so
  Hurricane Alerts showed `0` and Hurricane Activity could show `Quiet - No Active Storms or Alerts`
  or a level below the real one. Now Hurricane Alerts is `unknown` while the NWS feed is down, and
  Hurricane Activity is `unknown` unless the feed that worked already shows a `High` level, which
  the missing one can't change. The missing feed's counts in Activity's attributes have no value
  rather than `0`. (#33)
- **"Partly Cloudy" no longer shows as cloudy.** The weather entity and its forecasts mapped the
  NWS "Partly Cloudy" to `cloudy`; it is now `partlycloudy`. "Mostly Cloudy" stays `cloudy`, as in
  Home Assistant's own NWS integration. (#33)

## [0.7.3] - Current

Entities are unchanged from 0.7.2.

### Fixed
- `aiohttp` is no longer listed in the manifest's `requirements`. Home Assistant already ships it,
  and hassfest now fails any custom integration that lists a package Home Assistant itself depends
  on. Nothing changes at runtime: the integration uses the `aiohttp` that comes with Home Assistant.
- hassfest no longer warns that the integration has no `CONFIG_SCHEMA`. YAML setup was already
  removed and creates no entities. If `noaa_it_all:` is still in `configuration.yaml`, Home
  Assistant now logs that the integration doesn't support YAML setup and adds an entry under
  **Settings** → **Repairs** with a link to add the integration from the UI.

### Changed
- The README no longer says YAML setup provides global sensors or keeps working without
  coordinates. YAML setup was already removed and creates no entities. The FAQ now says setup
  requires coordinates, and the stale YAML lines under Binary Sensors Always Off and Update
  Frequency are gone.
- The README no longer shows the GitHub downloads and Tracked Installs badges. Releases carry no
  download assets, so the downloads badge always read 0, and the Tracked Installs badge never
  showed a working count.
- The README's Troubleshooting section now explains the "icon not available" placeholder HACS
  shows for this integration, in its repository list and under **Settings** → **Updates**. HACS
  still loads icons from the public brands site, which stopped accepting custom integrations in
  Home Assistant 2026.3. The section also gives an optional `customize` snippet that puts the
  icon on the Updates entry.

## [0.7.2]

### Fixed
- **Observations no longer go unavailable when the nearest station stops answering.** Only the
  nearest NWS station was kept, so when it failed every observation sensor and the weather
  entity stayed unavailable for as long as the outage lasted, and a restart picked the same
  station again. The nearest three are now kept and the first one that answers is used. The
  nearest is still tried first on every refresh, so it takes over again once it recovers. The
  `station_id` attribute shows which station the reading came from. A station that keeps
  answering with an old reading is not detected yet (#42).
- When every station fails, the error now names each station tried and why, including timeouts,
  which used to be logged with no reason at all.

## [0.7.1]

### Added
- **East Pacific tropical outlook image.** `image.noaa_hurricane_pacific_outlook_image`, on the
  existing **NOAA Hurricane** device. The NHC publishes its two-day tropical weather outlook as
  one graphic per basin, so the Atlantic map that shipped until now showed nothing at all for a
  storm off Baja California. Both basins now have their own tile.

### Changed
- The Atlantic outlook image (`image.noaa_hurricane_outlook_image`) now uses NHC's larger
  `xgtwo_atl_2d0.png` rendering instead of `two_atl_2d0.png`. Same map, more readable on a
  dashboard. The entity ID and name are unchanged, so existing cards and automations keep
  working.

## [0.7.0]

### Added
- **Solar and lunar eclipses, worked out for where you actually are.** Three sensors and two
  binary sensors on the existing **NOAA {OFFICE} Space** device, answering one question: if you
  walk outside, what will you see?

  - **Eclipse Visible Now** turns on an hour before first contact and off at last contact. This
    is the one to trigger an announcement from. Expect it on for a few hours a year at most, and
    in many years not at all.
  - **Eclipse Coming Up** turns on two weeks ahead of an eclipse worth planning around — a
    higher bar, because a partial eclipse worth glancing at is not one worth booking the day off.
  - **Eclipse Coverage** is the "will I get 29% or the whole thing" number.
  - **Next Eclipse Time** is the date to put on a dashboard — the moment the eclipse becomes
    watchable from where you are, published as a real timestamp rather than a string. Home
    Assistant renders it natively ("in 3 days", "8:29 PM") and a time trigger can fire straight
    off it, offset and all, with no templating. It reads `unknown` when nothing is due, which for
    a timestamp is the honest answer rather than a placeholder.
  - **Eclipse Viewing Score** and **Next Eclipse** fill in the rest.

  Things worth knowing:
  - **It reports *your* eclipse, not the headline.** A total solar eclipse is total along a strip
    a couple of hundred kilometres wide and merely partial across a continent either side of it.
    Telling somebody who will see 43% that there is a Total Solar Eclipse tonight would be the
    most misleading thing this could do, so the type is always re-derived from your own geometry,
    with the global classification kept alongside as `global_type`.
  - **Everything is measured at the moment you can actually watch.** Coverage, the viewing score
    and `look_towards` all come from the best moment the Sun or Moon is above your horizon, not
    from the geometric maximum — which, for a site where the body sets mid-eclipse, happens
    underground. `visible_fraction` says how much of the event you get at all, and
    `altitude_at_maximum` still reports the geometric peak for reference.

    This is the distinction the whole feature turns on. New York's 2026-03-03 total lunar
    eclipse is visible there for nearly three hours and then sets before greatest eclipse; scored
    on the geometry at maximum it comes out as 0, "Poor", with the alert silent throughout, which
    is the exact opposite of the truth.
  - **Two percentages, because there are two honest readings.** `disc_covered` is the fraction of
    the disc's *area* hidden. Eclipse *magnitude*, the figure usually quoted, is the fraction of
    its *diameter* — magnitude 0.5 is only 39% covered. Both are reported.
  - **⚠️ Eye safety is part of the data.** Every solar eclipse carries `eye_protection_required`,
    `safe_without_filter` and an ISO 12312-2 notice, on both binary sensors as well as the score
    sensor — because the automation that fires from them is exactly the one that sends somebody
    outside to look at the Sun. Only **totality** is ever safe unfiltered. An **annular** eclipse
    never is: there is still a complete ring of photosphere at maximum.
  - **Lunar eclipses need no data at all** and stay correct indefinitely. Solar eclipses need
    Besselian elements from full planetary ephemerides, so NASA's are bundled for **2025–2075**
    — 114 eclipses, about 70 KB. Still no API call, no API key and no extra dependency. Extend or
    regenerate the span with `python3 scripts/build_eclipse_catalog.py`. Past the end of it the
    solar half says so and the lunar half carries on. *Eclipse Predictions by Fred Espenak,
    NASA's GSFC.*
  - **Contact times land within 20 seconds** of NASA's published values, checked against all 114
    catalogued eclipses. Each entry carries NASA's own answer at greatest eclipse purely so the
    test-suite can check the solver reproduces it — 114 regression cases with no hand-typed
    expected values and nothing that goes stale.
  - **The "go outside" alert gives an hour's warning from first contact**, not from maximum —
    a lunar eclipse runs nearly three hours between the two, so measuring the lead against
    maximum would mean no warning at all.
  - **The Moon gets its own horizon.** It is close enough to have about a degree of horizontal
    parallax, so the geocentric altitude at which it truly rises and sets sits slightly *above*
    zero rather than below it (Meeus: `h0 = 0.7275·π − 0.5667`). Using the Sun's figure counts
    about five minutes per eclipse as watchable while the Moon is really down.
  - **The eclipse coordinator re-paces itself**, which no other coordinator here does. The others
    watch conditions that drift over hours; totality lasts two minutes. It recomputes hourly,
    every five minutes within six hours of first contact, and every minute while one is under way.
  - **Like the meteor score, it knows nothing about cloud** — deliberately, so the percentages
    stay correct for an eclipse fifty years out. Pair it with
    `sensor.noaa_{office}_weather_cloud_cover` in an automation; the README has an example.
  - **There is no eclipse map image entity.** One was built and then removed: NASA hosts a single
    static plot per eclipse, so the picture would have been unchanging for months at a time,
    absent entirely for the third of eclipses that are purely partial, and gone altogether past
    2050 where NASA's index stops. An image platform is for things that refresh, and eclipse
    predictions do not. The numbers are the product here.

### Changed
- The eclipse forecast is computed in an executor rather than on the event loop. A refresh
  measures 75-100 ms, an order of magnitude more than the meteor forecast whose docstring gives
  "well under 10 ms" as its reason for running inline — and this one polls every minute while an
  eclipse is under way, which is exactly when it matters.
- The watchable window is now reported in UTC as well as local time, and its edges are exact:
  where the Sun or Moon is above the horizon when the eclipse begins the window starts with the
  eclipse itself rather than with the next sample of the internal scan grid, which was up to a
  minute late. That instant is what tells somebody when to walk outside, so a minute matters.
- `astro.py` gained `delta_t_seconds()`, and the module docstring no longer claims that modelling
  the TT–UT offset would be false precision. It is, for meteors. It is not for eclipse contact
  timing, where leaving it out costs up to two minutes — the whole point there being the instant a
  shadow edge crosses one spot on a rotating Earth.
- The observer-timezone cache is now shared between the two coordinators that compute rather than
  fetch, instead of being copied.

## [0.6.0]

### Added
- **The radar loop can now cover up to 24 hours instead of NOAA's fixed 50 minutes.** NOAA
  publishes a ready-made animation at `{SITE}_loop.gif`, but it is fixed at ten frames covering
  roughly 50 minutes, and only those ten frames exist on its server — so a longer loop cannot be
  downloaded, it has to be collected. The Radar Loop entity now fetches the latest single scan on
  each refresh, files it under the time NOAA published it, and assembles the animation itself from
  an evenly time-spaced sample of what it holds.

  Set the window under **Settings → Devices & Services → NOAA It All → Configure**, which gained a
  third step. It defaults to **24 hours**; `0` restores the previous behaviour exactly — NOAA's own
  loop, proxied unchanged, with nothing written to disk.

  Things worth knowing:
  - **The loop fills in over time.** A freshly configured loop is only as long as the history
    collected so far and reaches its full length after that many hours of uptime. Below six frames
    the card shows NOAA's own loop instead, so it is never blank and never worse than before.
  - **Frames survive restarts**, stored as one small GIF per scan under
    `<config>/noaa_it_all/radar_frames/<RADAR_SITE>/`. Budget a few megabytes per radar site.
    Anything outside the window — or dated in the future by a wrong clock — is pruned on every
    refresh. The directory is removed when the integration is deleted, when the entry is switched
    to another forecast office, and when the option is set back to `0`, unless another configured
    office is still building a loop from the same radar site.
  - **The animation is larger than NOAA's**, and every open dashboard re-downloads it whenever it
    changes. A 24-hour loop is capped at 72 frames (one every 20 minutes) and plays through in
    about ten seconds; shorter windows are proportionally finer, with a 6-hour loop keeping roughly
    one frame per scan.
  - Frames are identified by `Last-Modified` — the time NOAA published the scan — which puts them
    on the real volume-scan cadence rather than on our refresh boundary, and makes two refreshes
    that see the same scan resolve to the same file. Hashing the image bytes would have been
    actively wrong: two consecutive scans of a clear sky are genuinely identical, so a quiet night
    would collapse into a single frame and the loop would cut straight from "clear" to "storm" with
    no sense of time passing.
  - Every failure — too few frames yet, Pillow missing, assembly failing, a disk that will not take
    the frame — falls back to NOAA's own loop, and no failure path changes the picture already on
    screen.
- **The Radar Loop entity exposes what it is actually showing.** `loop_mode` is `local` when the
  animation was built here and `upstream` when it is NOAA's, alongside `loop_hours`, `frame_count`,
  `window_start` and `window_end` — so a loop quietly shorter than configured is visible from a
  template rather than only from the logs.

### Changed
- **The locally built loop is opaque where NOAA's is transparent.** Source frames are transparent
  overlays that each carry their own palette, and reconciling per-frame transparency across
  differing palettes is the most reliable way to produce a psychedelic radar loop. Frames are
  composited onto a solid black background before being combined. Cards that relied on the radar
  loop being transparent over a custom background will see black instead; set the option to `0` to
  keep NOAA's transparent animation.
- **Cached image validators are only offered back to the URL they came from.** The radar loop
  entity fetches two different resources, and an `ETag` from the single frame must never be sent as
  a validator for the animation — a server answering `304` to that would hand back the wrong image.

## [0.5.3] - Previous

### Fixed
- **A network blip no longer blanks the NOAA image cards.** Every image entity's `async_image()`
  returned `b""` on any failure, and Home Assistant treats empty bytes as an error and turns them
  into an HTTP 500 — so a momentary `Cannot connect to host services.swpc.noaa.gov:443 ... [Timeout
  while contacting DNS servers]` was enough to replace a perfectly good picture with a broken tile.
  Nothing was cached, so there was nothing to fall back on. The image bytes are now kept in memory
  and re-served: a failed refresh changes neither the cached frame nor `image_last_updated`, so the
  previous picture stays on the dashboard until a later refresh replaces it.
- **Images are fetched on a timer instead of while serving the HTTP request.** All seven entities
  now fetch in the background every 10 minutes, so a slow NOAA can no longer blow Home Assistant's
  10-second image-proxy budget, and several dashboard clients asking at once no longer each start
  their own request. The first fetch is scheduled rather than awaited during setup, so an
  unreachable NOAA cannot hold up the config entry.
- **`entity_picture` now points at Home Assistant's image proxy** (`/api/image_proxy/...`) once a
  frame has been fetched, instead of always sending the browser straight to `services.swpc.noaa.gov`.
  This is what makes the cache reachable — previously the browser fetched NOAA itself and the
  entity's own bytes were never used, so the card broke whenever *the browser* could not reach NOAA.
  Until the first successful fetch the entity still falls back to the upstream URL, so a restart
  while Home Assistant's own resolver is broken still renders if the browser's network is fine.
- **A total-request timeout is no longer reported as an unexpected error.** `aiohttp`'s
  `ClientTimeout` expiry raises `asyncio.TimeoutError`, which is not an `aiohttp.ClientError`, so it
  fell through to the catch-all arm and logged `Unexpected error fetching ... image`. Timeouts, DNS
  failures, connection resets and server disconnects are now classified together as transient.
- **Transient failures no longer log an error per blip.** A `cloud_polling` integration losing its
  upstream for a minute is normal. Consecutive failures now stay at debug while a cached frame is
  still being served, warn once the outage has lasted about half an hour, and only escalate to error
  after roughly an hour — and then only periodically. Recovery logs a single info line. A failure
  that is *not* transient (a 404, a content type that is not an image) still warns immediately, as
  does any failure while there is no cached image to show.
- **The declared content type now matches the actual image format.** Home Assistant defaults every
  image entity to `image/jpeg`; five of the seven are not JPEGs. The geoelectric field and hurricane
  outlook images are PNG, both radar images are GIF, and the content type reported by NOAA is
  adopted when it differs.
- **A single failed Points API lookup no longer disables forecasts until a restart.** This is the
  cause of the recurring `Error fetching NOAA Forecasts data: All forecast API requests failed`.
  `ForecastCoordinator._resolve_forecast_urls()` set `self._urls_fetched = True` in its `except`
  branch as well as on success, so one transient failure left both forecast URLs `None` with no way
  to retry — and because each fetch is guarded by `if self._forecast_url:`, no request was even
  attempted afterwards. Every subsequent refresh went straight to `UpdateFailed`, forever. The flag
  is now only latched on success, so the next 10-minute cycle re-resolves. The same latch was in
  `ObservationsCoordinator._resolve_station()` and `CloudCoverCoordinator._resolve_gridpoint_url()`,
  where it silently retired the observation-station and gridpoint lookups; both are fixed too.
- **Space weather and hurricane requests now send a `User-Agent`.** They were the only 5 of 19
  outbound requests without one, and `_HURRICANE_ALERTS_URL` points at `api.weather.gov`, which
  requires it.
- **`All X API requests failed` now says which endpoints failed and why.** The message discarded
  every underlying exception, so the log line naming the problem was useless on its own and the real
  cause sat in separate `WARNING` lines above it — when a request had been attempted at all. Failures
  are now collected and appended, e.g. `All forecast API requests failed: Points API lookup
  (ClientConnectorError: Cannot connect to host api.weather.gov:443 ...)`.
- **`coordinator.py` now has behavioural tests** (`tests/test_coordinator.py`). It had none, across
  773 lines and 10 coordinators, which is how the latch bug survived. Every new test was confirmed
  to fail against the pre-fix code.

### Changed
- **The seven image entity classes now share a `NoaaImageEntity` base.** Each was a near-identical
  copy of the same ~70 lines, which is why the `b""` bug existed in seven places at once. Subclasses
  keep only what differs: name, unique ID, device info, upstream URL, content type and a log label.
- **Image entities now report a state.** Previously all seven sat at `unknown` forever, because
  `image_last_updated` was never set. The state is now an ISO-8601 timestamp that advances whenever
  the image bytes change, which also makes "this image has gone stale" templatable.
- **The `User-Agent` now identifies this integration honestly.** It was
  `HomeAssistant/NOAA-Integration` on all 17 outbound request sites: generic, unversioned, carrying no
  contact information, and implying Home Assistant core rather than a third-party custom integration.
  `api.weather.gov` requires a User-Agent and asks that it be unique to the application, with a website
  or email so they can make contact instead of simply blocking traffic they cannot place — which matters
  more now that the integration polls on a timer. It is now
  `noaa_it_all/<version> (+https://github.com/dawg-io/noaa_it_all)`, built from `manifest.json` at import
  so a release bump is the only edit needed — `const.VERSION` and `const.DOCUMENTATION_URL` now read from
  there, and `tests/test_manifest.py` fails if either is ever pasted back in as a literal. A contact email
  may be added to the string later.
- **Refreshes revalidate with `ETag` / `Last-Modified`.** Because the integration now polls whether
  or not anyone is looking at the dashboard, conditional requests keep the steady-state cost close
  to zero for sources that publish infrequently. Requests also send the integration's `User-Agent`,
  matching the coordinators.

- **The documented dashboard templates no longer blow up during startup.** Home Assistant renders
  dashboard templates as soon as the frontend subscribes to them, which on a cold boot can be before
  this integration has registered its entities — `async_setup_entry` awaits an initial refresh of ten
  coordinators, all making live NWS calls, before forwarding any platform. In that window
  `state_attr(...)` and `states.sensor....` both return `None`, so the README's own examples raised
  `TypeError: 'NoneType' object is not iterable` and `UndefinedError: None has no element 0`, one
  traceback per card, intermittently. The three Extended Forecast cards, the upcoming-meteor-shower
  loop, the mobile header and the two alert automations now guard with `or []` and a truth test, and
  the Dashboard Card Examples section explains the race so new cards get written the same way. The
  sensors themselves were never at fault: `periods` and `upcoming` are always published as lists.
- **Removed a duplicated "Dashboard Card Examples" heading** in `README.md`.

### Known limitations
- Two configured NWS offices means two entities fetching the byte-identical geoelectric and aurora
  images, since those URLs are office-independent. Harmless but wasteful; a shared per-URL fetcher
  is the follow-up.

## [0.5.2]

### Fixed
- **Image entities no longer log an error on every startup.** `image.py` sets up its entities with
  `async_add_entities(entities, True)`, so Home Assistant calls `async_update()` *before* adding
  each entity — and `entity_id` is not assigned until after the add. The explicit
  `self.async_write_ha_state()` inside every image `async_update()` therefore raised
  `NoEntitySpecifiedError` on that first call, which the surrounding `except Exception` turned into
  `Error during <image> update: No entity id specified for entity ...` — one line per image entity,
  every startup. All seven writes are removed. Home Assistant writes the state itself exactly once,
  in `add_to_platform_finish()` after the entity is added, so the explicit call was redundant then
  and fatal before then. `update_before_add=True` is kept, so the image URL is resolved as the
  entity is set up rather than left empty.
- **Documentation entity IDs now match the entities the integration actually creates.** Every
  `sensor.`/`binary_sensor.`/`image.`/`weather.` reference in `README.md`, `CONFIGURATION.md` and
  `info.md` was checked against the 45 entity IDs produced by instantiating the real entity classes.
  128 references were wrong — most were missing the device-group segment
  (`sensor.noaa_ilm_temperature` instead of `sensor.noaa_ilm_weather_temperature`), had a phantom
  one (`sensor.noaa_weather_hurricane_activity` instead of `sensor.noaa_hurricane_activity`), or
  used a renamed metric (`kp_index` instead of `planetary_k_index`). All examples now use one
  office code (`ilm`) throughout, so adapting one means changing that single token.
- **The documented naming rule is now the rule the code follows.** `README.md` claimed "All
  entities use `_attr_has_entity_name = True`"; three do not. The device table listed a
  `NOAA Surf` device that does not exist (it is `NOAA {OFFICE} Surf`) and omitted `NOAA Hurricane`;
  `CONFIGURATION.md`'s pattern omitted the device-group segment entirely. Both documents now carry
  an **Exceptions to the pattern** table listing the five entity IDs that contain no office code,
  so a find-and-replace does not corrupt them. The rule itself is stated correctly: Home Assistant
  prepends the device name whether or not an entity sets `has_entity_name` — that flag only decides
  whether a redundant device-name prefix is stripped off the entity's own name first
  (`entity_registry._async_get_full_entity_name`).
- **Broken copy/paste examples fixed.** `state_attr()` calls naming attributes that do not exist
  (`total_alerts`, `alert_types`, `office`, `issued_time`, `product_link`) now use the real keys
  (`alert_count`, `alerts`, `office_code`, `issue_time`); the aurora automation's `condition: sun`
  with both `after: sunset` and `before: sunrise` — unsatisfiable at every instant, so it never
  fired — is now a `sun.sun` state condition; wind direction reads its `cardinal_direction`
  attribute rather than the state, which is degrees; and `notify.mobile_app` is written
  `notify.mobile_app_your_phone`, since the bare service is never registered.
- **Update frequency and legacy YAML corrected.** The docs claimed a 5-minute refresh; coordinators
  run at `DEFAULT_SCAN_INTERVAL = 10` minutes, and meteor sensors at 30. Legacy YAML was documented
  as providing "global sensors only" — it creates no entities at all and logs an error, which the
  docs now say.

### Notes
- The geoelectric and aurora images are `image.noaa_{office}_space_geoelectric_field_image` and
  `image.noaa_{office}_space_aurora_forecast_image`. An earlier revision of this release documented
  them without the device prefix, on the mistaken belief that omitting `_attr_has_entity_name`
  suppressed it. It does not — the device name is always prepended.
- An image entity **disabled in the entity registry** is never added, so the pre-add update was the
  only update it ever ran — the error repeated on every update instead of firing once at startup.
  That is how this surfaced.
- The remaining `async_write_ha_state()` in `weather.py` is intentional and unaffected: it is the
  forecast-coordinator listener, registered in `async_added_to_hass()`, so it can only fire after
  `entity_id` is assigned, and there is no platform-side write behind it.
- **Image entities are not polled.** Home Assistant's `ImageEntity` sets `_attr_should_poll = False`
  upstream, and `entity_platform` only arms a polling timer when some entity reports `should_poll`.
  So `async_update()` runs exactly once and the module-level `SCAN_INTERVAL` in `image.py` has no
  effect — the cache-busting `?t=` suffix is fixed for the lifetime of the config entry, and each
  image entity's state stays `unknown` because `_attr_image_last_updated` is never set. This is
  pre-existing behaviour, unchanged by this release, and is tracked as a follow-up.
- `tests/test_image.py` now runs `async_update()` on all seven image entities with an
  `async_write_ha_state` that raises, asserting nothing is logged as an error and that the image URL
  is still populated, plus a source-level guard so a new image entity cannot reintroduce the
  pattern.

## [0.5.1]

### Fixed
- **The Configure screen no longer fails with a 500.** `NOAAOptionsFlow.__init__` assigned
  `self.config_entry`, but Home Assistant made `OptionsFlow.config_entry` a read-only property that
  the framework populates itself, so opening options raised
  `AttributeError: property 'config_entry' of 'NOAAOptionsFlow' object has no setter`. The options
  flow now takes no constructor argument and reads the entry through the inherited property.
- **Saved options are now actually used.** The options flow writes to `config_entry.options`, but
  every runtime read used `config_entry.data`, so changing the location saved without error and
  then had no effect on any entity. `__init__.py`, `sensor.py`, `binary_sensor.py`, `weather.py`
  and `image.py` now resolve their configuration through the new
  `entry_config.resolve_entry_config()` helper, which lets saved options override the values
  entered at initial setup and falls back to those values per key.
- **Changing the location takes effect without restarting Home Assistant.** Nothing reloaded the
  config entry when its options changed, and the coordinators capture the office code and
  coordinates at construction with no way to re-point them — so even a correct read still needed a
  restart. The entry now registers an update listener that reloads it, rebuilding the coordinators
  against the new location.
- The options form pre-fills from the location currently in effect rather than from the original
  setup values, so reopening Configure after a save no longer shows stale coordinates.

### Notes
- Changing the **forecast office** rewrites entity IDs, which are derived from the office code, so
  the previous office's entities are left behind for manual cleanup. The config entry's title and
  `unique_id` also still reflect the office and coordinates chosen at initial setup, because
  options are stored separately from entry data. Migrating this flow to Home Assistant's
  `async_step_reconfigure` would address both and is tracked separately.
- The test suite's fake `OptionsFlow` now exposes `config_entry` as a getter-only property,
  matching real Home Assistant. The previous permissive stub is why CI stayed green on a crash that
  reproduced on every supported install.

Reported by @JoeOster in [dawg-io/noaa_it_all#21](https://github.com/dawg-io/noaa_it_all/issues/21).

## [0.5.0]

### Added
- **Meteor shower alerts and viewing forecast**, in the `NOAA Space` device group:
  - `binary_sensor.noaa_{office}_space_meteor_shower_active` — turns on only when a shower is
    genuinely worth going outside for, gated on both a real predicted rate (>=5/hour) and usable
    sky conditions (score >=25) so it stays off most nights rather than sitting permanently on
    (about 50 nights a year measured from Wilmington NC, clustered around the major showers)
  - `sensor.noaa_{office}_space_meteor_shower_activity` — the shower most worth watching now
  - `sensor.noaa_{office}_space_next_meteor_shower` — next shower to peak, with an `upcoming`
    attribute listing the next five for dashboard cards
  - `sensor.noaa_{office}_space_meteor_viewing_score` — 0-100 sky-conditions score with the best
    viewing window, expected meteors/hour, moon state and the limiting factor
- Bundled catalog of 29 meteor showers (`meteor_catalog.py`) keyed by **solar longitude** rather
  than by date, sourced from the IMO Meteor Shower Calendar and the IAU Meteor Data Center.
- `astro.py` and `meteor.py`: standard-library positional astronomy and the meteor rate model,
  with no Home Assistant dependency, verified against Meeus worked examples 7.a, 12.a, 13.b,
  25.a, 47.a and 48.a.

### Notes
- **This feature makes no network requests.** NOAA publishes no meteor shower data — the NWS
  alert taxonomy covers terrestrial hazards and the Space Weather Prediction Center covers
  geomagnetic activity, not meteors — and no live feed is needed, because Earth crosses the same
  debris streams at the same point in its orbit every year. Peak times are computed locally from
  each shower's stored solar longitude, so the catalog never needs a date update.
- Computed peak times are accurate to about **±11 minutes**, far finer than the hours-wide spread
  of real shower maxima and than the precision to which published maxima are themselves quoted.
- The viewing score measures **sky conditions, not shower strength** — the shower's ZHR cancels
  out of the relation, so a minor shower riding high under a new moon scores well while the
  Perseids behind a full moon score badly. Shower strength is reported as `expected_per_hour`.
- The score accounts for radiant altitude, moonlight and astronomical darkness. It does **not**
  account for cloud cover; pair it with the existing Cloud Cover sensor if you want that.
- No new dependencies: `requirements` remains `aiohttp` and `voluptuous`.

### Fixed
- **Binary sensors no longer repeat the device name.** All five existing binary sensors set a
  full `_attr_name` containing `NOAA {office}` while also carrying a device, so Home Assistant
  prefixed the device name a second time — producing
  `binary_sensor.noaa_ilm_surf_noaa_ilm_unsafe_to_swim` and the friendly name
  "NOAA ILM Surf NOAA ILM Unsafe to Swim". They now use `_attr_has_entity_name = True` with a
  local-only name, matching every sensor in the integration. Found by running the integration on
  a live Home Assistant instance.
  - **Existing installations are unaffected in any way that breaks automations.** The `unique_id`
    values are unchanged, so the entity registry keeps the entity IDs it already assigned. Only
    the displayed friendly name changes. Fresh installations get the shorter IDs
    (`binary_sensor.noaa_{office}_surf_unsafe_to_swim`); see the migration table in the README.
- Corrected the binary sensor entity IDs throughout README.md and CONFIGURATION.md. They
  previously documented IDs such as `binary_sensor.noaa_ilm_unsafe_to_swim`, which Home Assistant
  never actually produced.

### Changed
- Meteor shower entities refresh every 30 minutes rather than the integration default of 10,
  since nothing is fetched and the best-of-night result is stable for hours.

## [0.3.13] - Previous

### Added
- Dedicated `NOAA Hurricane` device that groups all global hurricane / NHC entities (Hurricane Alerts, Hurricane Activity, Hurricane Outlook Image, GOES Air Mass, GOES GeoColor) into a single device, independent of any configured NWS office.
- Location-specific aurora visibility predictions with timing and duration
- Solar Radiation Storm alerts with S1-S5 classification and location-specific risk assessment
- Forecast Discussion sensor (AFD product) with meteorologist-written technical analysis
- Cloud Cover sensor from NWS gridpoint data
- Radar Timestamp sensor for tracking radar image freshness
- Feels Like (apparent temperature) sensor with wind chill / heat index
- Comprehensive NWS Active Alerts sensor with severity and urgency breakdowns

### Improved
- Weather observations now fetched from nearest station using coordinates (weather.gov API)
- Device grouping organises all entities under NOAA Space, NOAA Weather, NOAA Surf, NOAA Hurricane, and NOAA Weather [OFFICE]

### Breaking Changes
- Hurricane sensors and hurricane image entities are no longer duplicated per configured NWS office. Their `unique_id` values changed from `noaa_{office}_hurricane_*` / `noaa_{office}_goes_*` to global IDs (`noaa_hurricane_alerts`, `noaa_hurricane_activity`, `noaa_hurricane_outlook_image`, `noaa_goes_airmass_image`, `noaa_goes_geocolor_image`). Existing entity registry entries from previous versions will become orphaned and may need to be deleted; the new entities will be created automatically under the `NOAA Hurricane` device.

## [1.0.20]

### Breaking Changes
- **Latitude and Longitude are now required fields** in Config Flow setup
- Weather data now fetched from nearest observation station to configured coordinates
- Users must reconfigure the integration to provide coordinates

### Added
- Config Flow UI setup with NWS office selector and coordinate inputs
- Location-specific weather observations from nearest NWS station
- Binary sensors for Severe Weather, Flood/Winter, Heat/Air Quality, and Active Alerts

## [1.0.0]

### Added
- Initial release
- Planetary K-Index sensor
- Geomagnetic Storm measurements
- Hurricane alerts and activity sensors
- Geomagnetic field and aurora forecast image entities
- Legacy YAML configuration support
