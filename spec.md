## Solar Map

# Purpose

Provide a web-based screening estimate of rooftop solar electricity generation, system size, panel count, recommended panel tilt and azimuth, and approximate cost for a selected U.S. location.

The app is a planning and screening tool. It does not provide exact production forecasts, engineering designs, permits, installer quotes, or installation recommendations.

# Supported Scope

- The app supports locations in the United States.
- Results are estimates based on typical building, weather, panel, and cost assumptions.
- Existing-roof orientation is reported as a condition. The app does not claim that the roof itself can or should be physically reoriented.

# Users

- Homeowners considering or already operating rooftop solar equipment
- Building owners and property buyers
- Solar installation researchers and enthusiasts

# Screens

The main screen has a map that occupies most of the page.

- A left-side panel contains address or map-point selection, roof inputs, optional cost inputs, and the estimate button.
- The map shows the selected location.
- The results area presents a breakdown, major assumptions, and an overall uncertainty notice.
- Loading, address-not-found, no-irradiance-data, invalid-input, and map-provider-error states are shown with plain-language messages.
- The layout is responsive for desktop and mobile browsers.
- Roof properties are entered by the user; the app does not automatically detect roof geometry from the map.

# Platform and Structure

- Web application
- Uses a map and address-search provider that supports U.S. locations
- Uses National Solar Radiation Database solar irradiance data
- Stores no personal address history unless the user explicitly enables a future saved-search feature

# Inputs

## Location

- U.S. street address, or
- A latitude and longitude selected on the map

## Building

- Building type: residential, commercial, warehouse, or other
- Usable roof area in square feet
- Roof tilt in degrees
- Roof azimuth in degrees clockwise from north
- Approximate shading level: none, light, medium, or heavy

The user excludes unusable areas and setbacks from usable roof area.

## System

- Panel model or panel option
- Optional panel rated power in watts DC
- Optional panel area in square feet
- Optional electricity price in U.S. dollars per kWh
- Optional installation-cost estimate in U.S. dollars

All primary inputs are labeled with units. Unknown building values use documented typical assumptions.

# Panel and System Assumptions

- The default estimate assumes a typical 400-watt DC panel.
- The default estimate assumes a typical panel size of 65.4 inches by 39.4 inches.
- Panel count is the whole number of panels that fit within usable roof area, with a 10-percent roof-area reserve.
- The estimate is area-based and does not guarantee a roof layout.
- System size is panel count multiplied by panel rated power in watts DC, converted to kW DC.

# Calculations

## Annual Energy

- Retrieve typical annual or monthly irradiance and weather data for the location from the National Solar Radiation Database.
- Convert irradiance and system configuration into estimated annual AC electricity in kWh/year.
- Use standard system-loss assumptions and the selected shading level.
- Present a reasonable low/high estimate range instead of false-precision values.

## Panel Configuration

- Recommend a panel tilt in degrees by comparing modeled annual generation at candidate tilt angles.
- Recommend panel azimuth in degrees clockwise from north when roof orientation is known.
- If roof azimuth is unknown, assume a south-facing roof for a rough estimate.
- Show the entered roof tilt separately. Achieving a different panel tilt may require mounting hardware.
- A roof that cannot accept the recommended configuration should be reported as unsuitable for that configuration.

## Cost

- Estimate installation cost using a user-provided value or a U.S.-regional typical cost-per-watt DC assumption.
- Estimate lifetime ownership cost as installation cost plus maintenance and inverter replacement assumptions over a configured service life.
- Exclude financing, incentives, taxes, and electricity-bill savings unless a future feature explicitly adds them.
- Label all currency values in U.S. dollars.

## Typical Assumptions

- Standard system-loss assumption: 14 percent
- Analysis period: 25 years
- Panel degradation: 0.5 percent per year
- No exact shade model unless measured shade data is available
- U.S.-dollar costs are planning estimates and may not reflect local labor or permit rates

# Outputs

- Usable roof area in square feet
- Estimated panel count
- Estimated system size in kW DC
- Recommended panel tilt in degrees
- Recommended panel azimuth in degrees, when enough data is available
- Estimated annual AC electricity production in kWh/year
- Low/high estimated annual production range in kWh/year
- Estimated installation cost in U.S. dollars
- Estimated lifetime ownership cost in U.S. dollars
- Estimated annual electricity-cost savings in U.S. dollars/year, if an electricity price is available
- The NSRDB data source and period used
- Major assumptions and an explanation that results are estimates rather than quotes

# Data and Availability

- National Solar Radiation Database is the expected source for solar irradiance.
- The app should document the exact NSRDB dataset, data resolution, update period, and API usage.
- Address lookup, map display, and irradiance data failures should return nonblocking messages and preserve entered values.

# Validation

# Out of Scope

- Locations outside the United States
- Automatic roof detection or roof-layout guarantees
- Engineering, permitting, or electrical-system design
- Exact installation labor quotations
- Roof modification design
- Financial guarantees
- Financing, incentives, tax treatment, and exact electricity-bill savings

# Nonfunctional Requirements

- Results should be produced in under 10 seconds for a typical connected request, excluding prolonged provider outages.
- The interface must have keyboard-accessible inputs and controls.
- The interface must work on common desktop and mobile browsers.
- Input and provider errors must be shown without clearing all user inputs.
- No unverified irradiance, cost, or orientation value should be presented as exact.

# Team Workflow
