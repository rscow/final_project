## Solar Map

# Purpose

Provide a web-based estimate of the solar energy a building could produce, an approximate panel layout and configuration, and the approximate installation and lifetime cost of a solar system.

The app is a planning and screening tool. It does not provide exact production forecasts, engineering designs, permits, or installation recommendations.

# Supported Scope

- The app supports locations in the United States.
- Results are estimates based on typical building, weather, panel, and cost assumptions.
- Existing-roof orientation is reported as a condition; the app does not claim that the roof itself can or should be physically reoriented.

# Users

- Homeowners considering or already operating solar equipment
- Building owners and property buyers
- Solar installation researchers and enthusiasts

Users may enter a location or inspect an estimated system for planning purposes.

# Screens

The main screen has a map that occupies most of the page.

- A left-side panel contains the inputs and the estimate button.
- An address search field and a map-point selection option provide location selection.
- The map shows the selected location.
- The results area presents a breakdown and an overall uncertainty notice.
- Loading, address-not-found, no-irradiance-data, invalid-input, and map-provider-error states are shown with plain-language messages.
- The layout is responsive for desktop and mobile browsers.

# Platform and Structure

- Web application
- Uses map and address-search provider services
- Uses National Solar Radiation Database solar irradiance data
- Stores no personal address history unless the user explicitly enables a future saved-search feature

# Inputs

## Location

- Street address, or
- A latitude and longitude selected on the map

## Building

- Building type: residential, commercial, warehouse, or other
- Usable roof area in square feet
- Roof slope in degrees
- Roof azimuth in degrees, if known
- Approximate shading level: none, light, medium, or heavy

## System

- Panel type or efficiency tier: standard, high-efficiency, or unknown
- Optional electricity price in US dollars per kWh
- Optional installation-cost estimate in US dollars

All primary inputs are labeled with units. Unknown building values use documented typical assumptions.

# Panel and System Assumptions

- The estimate assumes a typical 400-watt DC panel.
- The estimate assumes a typical panel size of 65.4 inches by 39.4 inches.
- These assumptions apply unless an advanced panel option is added in a future release.
- Panel count is limited by usable roof area, typical panel area, and a 10-percent roof-area reserve.
- System size is panel count multiplied by 400 watts DC, converted to kilowatts DC.

# Calculations

## Annual Energy

- Retrieve typical annual or monthly solar irradiance for the selected location from the National Solar Radiation Database.
- Convert irradiance and system configuration into estimated annual AC electricity in kWh/year.
- Use typical assumptions for inverter efficiency, system losses, and shading.
- Present a reasonable low/high estimate range instead of a false-precision annual value.

## Panel Configuration

- Recommend a panel tilt in degrees.
- When roof azimuth is known, recommend panel azimuth in degrees.
- If roof azimuth is unknown, assume a south-facing roof for a rough estimate.
- A roof that cannot accept the recommended configuration should be reported as unsuitable for that configuration; the app should not calculate or imply that the roof itself is moved or rebuilt.

## Cost

- Estimate installation cost using a user-provided installation-cost value or a US-regional typical cost per watt DC.
- Estimate lifetime cost by adding estimated installation cost, maintenance cost, and expected inverter replacement cost over the selected analysis period.
- Subtract no tax credit or incentive unless the user provides or selects a supported incentive assumption.
- Label all currency values in US dollars.

## Typical Assumptions

- Standard system-loss assumption: 14 percent
- Analysis period: 25 years
- Panel degradation: 0.5 percent per year
- No exact shade model unless measured shade data is available
- US-dollar costs are planning estimates and may not reflect local labor or permit rates

# Outputs

- Usable roof area in square feet
- Estimated panel count
- Estimated system size in kW DC
- Recommended panel tilt in degrees
- Recommended panel azimuth in degrees, when enough location or roof data is available
- Estimated annual AC electricity production in kWh/year
- Low/high estimated annual production range in kWh/year
- Estimated installation cost in US dollars
- Estimated lifetime cost in US dollars
- Estimated annual electricity-cost savings in US dollars/year
- A brief explanation of major assumptions
- A confidence or suitability notice for the estimate

# Data and Availability

- National Solar Radiation Database is the expected source for solar irradiance.
- The app should define and document the exact NSRDB dataset, data resolution, update period, and API usage.
- The app may use an address lookup provider for address-to-coordinate conversion.
- Address lookup, map display, and irradiance data failures should return nonblocking messages and preserve entered values.

# Validation

# Out of Scope

- Countries outside the United States
- Exact engineering or structural design
- Electrical-code compliance
- Permit approval
- Exact installation labor quotations
- Roof modification design
- Financial guarantees
- Global solar-incentive calculations

# Nonfunctional Requirements

- Results should be produced in under 10 seconds for a typical connected request, excluding prolonged provider outages.
- The interface must have keyboard-accessible inputs and controls.
- The interface must work on common desktop and mobile browsers.
- Input and provider errors must be shown without clearing all user inputs.
- No unverified irradiance, cost, or orientation value should be presented as exact.

# Team Workflow
