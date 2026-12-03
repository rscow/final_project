## Solar Map


# Purpose 
Provide a screening-level estimate of rooftop solar electricity generation, system size, panel count, recommended panel tilt, and cost for a selected U.S. location. Results are estimates for planning, not an engineering design or installer quote.


# Users 
People in the United States who are considering rooftop solar or want to understand the potential of an existing roof.


# Screens 
The map takes up most of the page. A form lets the user search for a U.S. address or select a map location, then enter usable roof area, roof tilt, roof azimuth, and a panel model or its specifications. The user selects a button to calculate and view the estimates. Roof properties are entered by the user; the app does not detect roof geometry from the map.


# Platform and Structure 
- Web app
- Use a map and address-lookup provider that supports U.S. locations; select the provider during implementation.


# Inputs 
- U.S. street address or a location selected on the map
- Usable roof area in square feet; the user excludes unusable areas and setbacks
- Roof tilt in degrees and roof azimuth in degrees clockwise from north
- Solar panel model, or panel rated power in watts DC and panel area in square feet
- Optional building type for display or cost categorization; it does not change the energy calculation unless a documented model is added


# Calculations 
- Retrieve solar irradiance and weather data for the location from the National Solar Radiation Database (NSRDB), and show the data source and period used.
- Estimate panel count as the whole number of panels that fit within the user-entered usable roof area, using the selected panel area. This is an area-based estimate, not a roof-layout guarantee.
- Calculate system size in kW DC from panel count and rated panel power.
- Estimate annual electricity generation in kWh/year using the NSRDB data, system size, roof tilt and azimuth, and a documented system-loss assumption. The estimate assumes no shading.
- Recommend a panel tilt by comparing modeled annual generation at candidate tilt angles for the selected location. Show the entered roof tilt separately; achieving a different panel tilt may require mounting hardware.
- Estimate installation cost using a documented, configurable cost-per-kW DC assumption. Estimate lifetime ownership cost as installation cost plus configured maintenance and replacement assumptions over a configured service life. Show these assumptions with the result; exclude financing, incentives, taxes, and electricity-bill savings.


# Outputs 
- Estimated annual electricity generation in kWh/year
- Estimated panel count in panels
- Estimated system size in kW DC
- Recommended panel tilt in degrees
- Estimated installation cost in U.S. dollars
- Estimated lifetime ownership cost in U.S. dollars, with the assumed service life and included costs shown
- Data source, data period, calculation assumptions, and a notice that results are estimates rather than a quote


# Validation
- Test panel-count and system-size calculations with known inputs, including roof area too small for one panel.
- For a documented set of U.S. locations and system inputs, compare annual generation with NREL PVWatts using matching assumptions and weather periods where available. Target a relative difference of no more than 20 percent; document cases where inputs or weather periods cannot be matched.
- Verify that unsupported locations and missing or invalid roof and panel inputs produce a clear validation message rather than an estimate.
- Verify that displayed quantities include their units and cost outputs are labeled in U.S. dollars.


# Out of Scope
- Locations outside the United States
- Automatic roof detection, roof-layout guarantees, and shading analysis
- Engineering, permitting, or electrical-system design
- Exact installer quotes, financing, incentives, tax treatment, and electricity-bill savings


# Team Workflow