# Mesoscale Ocean Dynamics and Subsurface Thermal Structure off Coquimbo, Chile

**An exploratory analysis of regional CROCO model outputs | 2000–2002**

**Carla Acuña** — Marine Biologist, MSc in Oceanography and Marine Environmental Management.

## Abstract

This study examines the relationship between rotation-dominated structures in the ocean circulation and the horizontal and vertical distribution of potential temperature off Coquimbo, within the Peru–Chile Current System. The workflow combines multidimensional oceanographic data processing, surface circulation diagnostics, thermal gradient analysis, reconstruction of physical depths, hydrographic and dynamical sections, and uncertainty estimation through spatial resampling.

The study covers three years of model output, with detailed analyses of surface dynamics and vertical thermal structure for six monthly periods: April and May of 2000, 2001, and 2002. The principal finding is a subsurface thermal contrast between cyclonic and anticyclonic regions that persists, although its magnitude decreases, after accounting for geographical differences. In four periods, the maximum vertical temperature gradient occurs at greater depths beneath anticyclonic cores, with consistent results across all three spatial block sizes tested. Vertical sections reveal differences in subsurface hydrographic structure and meridional circulation consistent with the polarity of two selected rotational cores.

The study is exploratory. It characterizes patterns in the model output and establishes a workflow for further research, without demonstrating causal relationships, long-term climate trends, or associations with fisheries.

## 1. Scientific background and research question

Regional circulation in the southeastern Pacific is influenced by coastal upwelling, eastern boundary currents, and mesoscale structures. Off central Chile, Contreras et al. (2019) documented the sensitivity of the vertical structure of subsurface eddies to model resolution. Chaigneau et al. (2011) characterized the three-dimensional thermohaline structure of mesoscale eddies using satellite altimetry and Argo profiles. These studies motivate the investigation of thermal structure at physical depths rather than at the sea surface alone.

Thermal structure also varies with distance from the coast and season. Letelier et al. (2009) described the seasonal variability of the upwelling front off central Chile using satellite and hydrographic observations. Direct comparisons between rotational polarities may therefore confound local thermal contrasts with the broader coastal–offshore gradient.

**Research question:** What horizontal and vertical thermal differences are associated with cyclonic and anticyclonic cores after accounting for their geographical distribution and the spatial dependence of the data?

## 2. Data and study domain

| Characteristic | Description |
|---|---|
| Data source | Outputs from an existing regional CROCO simulation |
| Approximate domain | 27.5–33.5°S; 75–71°W |
| Available period | 36 monthly files, 2000–2002 |
| Detailed analysis | April and May of 2000, 2001, and 2002; 183 daily records |
| Model grid | 252 × 152 horizontal grid cells; 50 vertical levels |
| Equivalent horizontal grid spacing | 2.662 km |
| Ocean area evaluated | 228,566.646 km² |
| Main variables | Potential temperature, practical salinity, sea surface height (SSH), horizontal velocity components, bathymetry, and grid metrics |

The model outputs were provided by the Centro de Estudios Avanzados en Zonas Áridas (CEAZA). The study periods are identified from the monthly files; the model time reference remains to be confirmed. The original NetCDF files are not distributed in this repository.


![Study area and regional model domain off Coquimbo, Chile](figures/01_study_domain.png)

*Figure 1. Location of the study area off north-central Chile. (a) Continental Chile and the approximate model domain; (b) regional enlargement. The red outline denotes the approximate extent (27.5–33.5°S, 75–71°W), not the exact ocean grid mask. Basemap: [Natural Earth, 1:50m](https://www.naturalearthdata.com/); Coquimbo coordinates: [UNGEGN](https://ungegn.un.org/dashboard/cities/details?id=2996), Instituto Geográfico Militar de Chile.*

## 3. Methodology

| Step | Method and rationale |
|---|---|
| Data quality and spatial representativeness | Checks of grid consistency, units, temporal continuity, valid data, and common spatial support. Grid-cell area weighting is applied to compare equivalent ocean areas. |
| Surface dynamics | Kinetic energy of the mean flow and its daily fluctuations, relative vorticity normalized by the Coriolis parameter, and the Okubo–Weiss criterion (Okubo, 1970; Weiss, 1991). The classification identifies rotation-dominated regions rather than a catalogue of individually tracked eddies. |
| Physical and geometric consistency | Comparison with local sea surface height and temperature anomalies relative to a surrounding annulus of 25–75 km. Connected components and closed SSH contours are evaluated, including ambiguous associations. See Chelton et al. (2011) for the conceptual basis of contour-based eddy identification. |
| Horizontal thermal gradients | A common 90th-percentile threshold (P90 = 0.04448 °C/km) is calculated from the pooled distribution. Associations with core interiors, margins (10 km reference distance), and the surrounding ocean are assessed alongside distance from the coast. |
| Vertical structure | Physical depths are reconstructed from terrain-following coordinates (Vtransform = 2), bathymetry, and sea surface elevation. Temperature is interpolated for each record before monthly averaging, without extrapolation. Fixed vertical ranges of 5–100 m and 5–500 m are compared. See the CROCO technical documentation. |
| Geographical adjustment | Anticyclonic minus cyclonic (A − C) contrasts are estimated within shared strata of distance from the coast and latitude, using reference intervals of 25 km × 0.5°. Strata are weighted by their equivalent common area. Sensitivity to stratum size and origin is assessed. |
| Uncertainty estimation | Residual semivariograms and joint spatial block bootstrap resampling, with sensitivity to block size, orientation, and origin. Configurations with insufficient spatial support are excluded. For the final maximum-gradient diagnostics, 3,000 bootstrap replicates and block sizes of 75, 110, and 150 km are used to estimate pointwise 95% confidence intervals. See Lahiri (2003). |
| Maximum vertical temperature gradient | Depth and magnitude of the maximum vertical cooling rate within a reference depth range of 5–150 m. Sensitivity to alternative depth ranges and spatial support is assessed. This is an operational thermal diagnostic rather than a direct estimate of the pycnocline or mixed layer depth. |
| Hydrographic sections | A fixed zonal transect near 30°S is compared across the six monthly periods on common spatial support at each depth. Two additional sections in May 2002 intersect selected cyclonic and anticyclonic connected components. Core centres are defined by the extreme local SSH anomaly within the interior of each component. Daily temperature, salinity and horizontal velocities are interpolated to physical depths between 5 and 500 m before monthly averaging. Velocities are collocated and rotated to geographical coordinates. |
| Thermodynamic and dynamical diagnostics | Absolute Salinity, Conservative Temperature, potential density anomaly (σ₀), and squared buoyancy frequency (N²) are calculated using TEOS-10 (IOC, SCOR, & IAPSO, 2010). Normalized relative vorticity (ζ/f) and an estimate of normalized potential vorticity (q/f) are derived from the velocity and buoyancy fields on physical depth levels. The latter includes vertical shear and horizontal buoyancy gradients under the traditional approximation, neglecting horizontal gradients of vertical velocity. |

**Computational tools:** Python, NumPy, pandas, xarray, SciPy, Matplotlib, pyproj, GSW (3.6.23), and NetCDF.

## 4. Results

### 4.1. Upper-layer circulation and thermal structure

Monthly mean potential temperature, horizontal current vectors and sea surface height from March to June 2002 provide regional context for the subsequent comparison of April and May over the three years.

![Monthly potential temperature and upper-layer currents, March–June 2002](figures/02_temperature_currents_2002.png)

*Figure 2. Monthly mean potential temperature (°C; colour) and upper-layer horizontal current vectors, March–June 2002. The reference vector corresponds to 0.5 m/s.*

![Monthly sea surface height and upper-layer currents, March–June 2002](figures/03_ssh_currents_2002.png)

*Figure 3. Monthly mean model sea surface height (m; colour) and upper-layer horizontal current vectors, March–June 2002. Sea surface height refers to the model sea surface elevation, not anomalies relative to a climatology. The reference vector corresponds to 0.5 m/s.*

![Interannual comparison of upper-layer currents](figures/04_upper_layer_currents_2000_2002.png)

*Figure 4. Magnitude of the monthly mean upper-layer horizontal current (m/s; colour) and velocity vectors, April and May 2000–2002. The common colour scale facilitates comparisons among periods.*


### 4.2. Rotational cores and consistency with sea surface height

![Local sea surface height anomalies within rotational cores](figures/05_local_ssh_anomalies.png)

*Figure 5. Local sea surface height anomalies (cm) within rotational cores in April and May 2000–2002. The diverging colour scale represents negative anomalies in blue and positive anomalies in red.*

The fraction of core area exhibiting the expected sign of the local SSH anomaly reaches **94.4–98.9% for cyclonic cores** and **89.3–95.3% for anticyclonic cores**. Agreement with surface temperature anomalies is more variable. The consistency between circulation and SSH supports the physical interpretation of the classification, although both variables are derived from the same simulation.

![Consistency of the dynamical classification with sea surface height and temperature](figures/06_physical_consistency.png)

*Figure 6. Percentage of core area exhibiting the expected anomaly sign. Agreement is evaluated between variables from the same simulation.*

In the reference configuration (four-neighbour connectivity and a 1 cm SSH contour interval), 199 of 857 connected components are associated with closed contours. Only 29 have a single candidate seed, whereas 170 have multiple-seed associations. Geometric correspondence is therefore frequently limited. Unlike the temporal eddy tracking described by Chelton et al. (2011), this analysis examines structures in monthly mean fields rather than trajectories or eddy life cycles.

![Geometric correspondence between rotational cores and closed SSH contours](figures/07_geometric_correspondence.png)

*Figure 7. Cyclonic (light blue) and anticyclonic (light red) cores overlaid with reference SSH contours at 1 cm intervals. Dashed lines indicate contours associated with multiple seeds.*

![Relationship between temperature and sea surface height anomalies](figures/08_thermal_dynamical_relationship.png)

*Figure 8. Each marker represents a connected component. Colour denotes rotational polarity, marker size represents component area (capped at the 95th percentile), and black crosses indicate proximity to the model domain boundary.*

### 4.3. Horizontal thermal gradients

Regions where the thermal gradient exceeds the pooled 90th percentile account for approximately **7–12%** of the ocean area included in the analysis across the six periods. High-gradient regions occur preferentially at core margins and in the nearby surrounding ocean, with spatial variability across coastal distance bands. These patterns are consistent with a heterogeneous distribution of potential frontal zones, but do not demonstrate that rotational cores generate the fronts.

Frontal area percentages in regions with limited spatial support should be interpreted with caution, particularly within some coastal distance bands in April 2002.

The occurrence of upwelling fronts and mesoscale structures off central Chile (Letelier et al., 2009) provides regional context for the enhanced gradients, without establishing a specific generation mechanism.

### 4.4. Vertical thermal contrast and geographical adjustment

![Geographically adjusted vertical temperature contrast](figures/09_adjusted_temperature_contrast.png)

*Figure 9. Anticyclonic minus cyclonic (A − C) potential temperature difference as a function of depth. Grey: unadjusted contrast; blue and orange: geographically adjusted contrasts over fixed depth ranges. Shading indicates sensitivity to geographical stratification, not a confidence interval.*

The unadjusted contrast is positive at all depths examined and generally reaches its maximum between 30 and 50 m. Geographical adjustment substantially reduces several contrasts, highlighting the influence of the coastal–offshore and latitudinal distribution of the cores. Nevertheless, positive contrasts persist throughout much of the upper ocean.

![Robustness of the vertical thermal contrast](figures/10_vertical_contrast_robustness.png)

*Figure 10. Approximate 95% simultaneous confidence band and envelope across admissible spatial block configurations. April 2002 is shown as a descriptive estimate only, because none of the configurations meets the spatial support criteria.*

In the five periods with admissible resampling configurations, the contrast is consistently positive at the sampled depths of **10, 20, and 30 m**. This finding is restricted to the depths and periods examined. Geographical overlap for the fixed depth range extending to 500 m is limited (5.9–14.9%), restricting the comparison to shared areas. The results illustrate the importance of examining the three-dimensional thermal structure of rotational features, as motivated by Chaigneau et al. (2011), but do not reproduce or validate their observational estimates.

### 4.5. Depth and magnitude of the maximum vertical temperature gradient

The regional mean depth of the maximum vertical temperature gradient increases from April to May in each of the three years studied. After geographical adjustment, all six depth estimates indicate a deeper maximum vertical temperature gradient beneath anticyclonic cores. Consistency across spatial block sizes varies by period.

| Period | A − C depth (m) | 95% CI, 110 km (m) | A − C gradient magnitude (°C/m) | 95% CI, 110 km (°C/m) |
|---|---:|---|---:|---|
| Apr. 2000 | 5.57 | [3.43, 6.83] | −0.0021 | [−0.0184, 0.0136] |
| Apr. 2001 | 1.53 | [−0.70, 3.88] | 0.0208 | [0.0058, 0.0339] |
| Apr. 2002 | 4.63 | Not admissible | 0.0032 | Not admissible |
| May 2000 | 6.94 | [3.62, 11.17] | 0.0087 | [−0.0015, 0.0226] |
| May 2001 | 5.12 | [3.49, 6.32] | 0.0114 | [0.0014, 0.0278] |
| May 2002 | 6.04 | [3.00, 8.54] | 0.0490 | [0.0181, 0.0727] |

*Table 1. Geographically adjusted estimates on fixed spatial support over 5–500 m. The 95% confidence intervals are pointwise percentile bootstrap intervals for each outcome and period, rather than simultaneous intervals.*

![Spatial block bootstrap for maximum vertical temperature gradient diagnostics](figures/11_maximum_gradient_bootstrap.png)

*Figure 11. Sensitivity to spatial block sizes of 75, 110, and 150 km. Crosses indicate configurations with insufficient spatial support; these are not interpreted as valid confidence intervals.*

In four periods (April 2000 and all three May periods), the depth contrast remains positive across all three block sizes, with estimates ranging from **5.12 to 6.94 m**. For April 2001, the confidence interval includes zero. For April 2002, only the 75 km block size meets the operational spatial support criteria, preventing a robust comparison across block sizes.

Contrasts in gradient magnitude are more variable. May 2002 is the only period with a positive contrast across all three block sizes, with an estimated difference of **0.0490 °C/m**. These results are compatible with a reorganization of thermal structure associated with circulation, but do not establish vertical pumping or the mechanisms responsible for isopycnal displacement and subsurface eddy formation. Spatial resolution and the variables required to assess such mechanisms are important limitations, also highlighted by Contreras et al. (2019).

### 4.6. Hydrographic and dynamical structure of selected rotational cores

![Potential temperature and isopycnals along the fixed 30°S transect](figures/12_fixed_transect_temperature_density.png)

*Figure 12. Monthly mean potential temperature (°C) and potential density anomaly (σ₀, kg m⁻³; black contours) along the fixed transect near 30°S in April and May 2000–2002. Common colour and depth scales facilitate comparisons among periods. The grey region denotes the continental margin and seafloor.*

The fixed transect reveals cooler upper-ocean conditions in May than in April and differences in the depth and geometry of isopycnals among years. The upward inclination of several isopycnals towards the coast is consistent with an upwelling-influenced hydrographic structure, although the sections alone do not establish its forcing mechanisms.

![Hydrographic and dynamical structure of cyclonic and anticyclonic cores in May 2002](figures/13_rotational_core_vertical_structure.png)

*Figure 13. Vertical structure of two selected rotational cores in May 2002. (a) Local SSH anomaly (cm) within classified rotational regions and transect locations; (b, c) potential temperature; (d, e) practical salinity; (f, g) northward velocity; (h, i) squared buoyancy frequency (N²); (j, k) normalized relative vorticity (ζ/f); (l, m) estimated normalized potential vorticity (q/f). Black contours denote σ₀ (kg m⁻³), and the vertical dotted lines mark the SSH-based core centres. Positive horizontal distances are eastward. Each pair uses a common colour scale. Negative values of N² and estimated q/f are retained in the calculations and represented by white at the lower end of the colour scales, distinct from the grey seafloor. Uncoloured areas in the SSH map are not necessarily regions of zero anomaly.*

The selected cyclonic core (30.51°S, 72.94°W) and anticyclonic core (32.29°S, 72.61°W) exhibit opposite local SSH anomaly signs and contrasting meridional circulation. The cyclonic section shows predominantly northward flow on its western flank and southward flow on its eastern flank, with an approximately reversed pattern in the anticyclonic section. These patterns are consistent with the respective rotational polarities in the Southern Hemisphere. The sections also reveal differences in isopycnal geometry, subsurface salinity and stratification. N² and estimated q/f are predominantly positive, with localized weak or negative values; these alone do not establish the occurrence of dynamical instabilities.

The vertical diagnostics complement the geographical adjustment in section 4.4 by illustrating the subsurface expression of individual rotational structures. Contreras et al. (2019) used hydrographic and dynamical sections to investigate subsurface eddies off central Chile. Here, the use of monthly mean fields and a coarser model grid limits comparison with their analysis of eddy formation. The two selected cores are illustrative cases at different latitudes, not a geographically controlled comparison or representative sample of all rotational structures.

## 5. Scientific relevance and limitations

This exploratory study establishes a regional analysis framework that accounts for the influence of geographical variability on local contrasts, quantifies uncertainty, and avoids treating spatially correlated grid cells as independent observations. The approach can be extended to longer periods and applied to studies of pelagic habitat. In particular, the vertical sections provide a methodological basis for investigating how mesoscale circulation relates to the hydrographic conditions experienced by pelagic fish in the Humboldt Current System.

Off central Chile, Correa-Ramirez et al. (2007) investigated the relationship between mesoscale dynamics and chlorophyll distribution. This provides a scientific rationale for future integration of oceanographic and fisheries data. However, the present study does not include chlorophyll, biomass, catch, fishing effort, or abundance observations. No biological response in anchoveta or other species is inferred.

- Six monthly periods of detailed analysis do not constitute a long-term climatology or provide a sufficient basis for assessing climate trends, extreme events, or climate attribution.
- The structures identified in monthly mean fields are not individually tracked eddies; persistence and transport are not demonstrated.
- The geographical adjustment is restricted to limited common spatial support, and bootstrap resampling does not account for every source of uncertainty.
- Local vertical grid spacing of approximately 7–8 m requires differences smaller than that spacing to be interpreted as aggregate contrasts, rather than individually resolved displacements.
- Independent validation against satellite altimetry, satellite sea surface temperature, or hydrographic profiles remains necessary, as does information on the simulation configuration and spin-up period.
- Salinity and density are characterized in vertical sections, but water-mass attribution, the role of the Peru–Chile Undercurrent, and interactions with the continental slope have not been established.
- Potential vorticity is estimated with a reduced diagnostic; monthly averaging and horizontal model resolution limit the interpretation of short-lived and submesoscale processes.

## 6. Future work

The next phase will extend the analysis to 11 years of CROCO output to investigate seasonal and interannual variability, assess the stability of the diagnostics, and evaluate the generalizability of the findings. In parallel, an oceanography–fisheries analysis is planned, subject to data availability, quality, permissions, and spatiotemporal overlap between the oceanographic and fisheries observations.

This repository presents selected figures and a methodological summary of the study. A [demonstration using synthetic data](synthetic_example.ipynb) illustrates spatial weighting of temperature profiles.

## Acknowledgements

I gratefully acknowledge the [Centro de Estudios Avanzados en Zonas Áridas (CEAZA)](https://www.ceaza.cl/), particularly [Dr Orlando Astudillo](https://www.ceaza.cl/investigadores/dr-orlando-astudillo/) and Dr Eduardo Flores Barraza, for providing access to the regional CROCO model outputs used in this study.

## References

1. Contreras, M., Pizarro, O., Dewitte, B., Sepulveda, H. H., & Renault, L. (2019). Subsurface mesoscale eddy generation in the ocean off central Chile. *Journal of Geophysical Research: Oceans, 124*, 5700–5722. https://doi.org/10.1029/2018JC014723
2. Chaigneau, A., Le Texier, M., Eldin, G., Grados, C., & Pizarro, O. (2011). Vertical structure of mesoscale eddies in the eastern South Pacific Ocean: A composite analysis from altimetry and Argo profiling floats. *Journal of Geophysical Research: Oceans, 116*, C11025. https://doi.org/10.1029/2011JC007134
3. Letelier, J., Pizarro, O., & Núñez, S. (2009). Seasonal variability of coastal upwelling and the upwelling front off central Chile. *Journal of Geophysical Research: Oceans*. https://doi.org/10.1029/2008JC005171
4. Correa-Ramirez, M. A., Hormazábal, S., & Yuras, G. (2007). Mesoscale eddies and high chlorophyll concentrations off central Chile (29°–39°S). *Geophysical Research Letters, 34*, L12604. https://doi.org/10.1029/2007GL029541
5. Okubo, A. (1970). Horizontal dispersion of floatable particles in the vicinity of velocity singularities such as convergences. *Deep Sea Research and Oceanographic Abstracts, 17*, 445–454. https://doi.org/10.1016/0011-7471(70)90059-8
6. Weiss, J. (1991). The dynamics of enstrophy transfer in two-dimensional hydrodynamics. *Physica D: Nonlinear Phenomena, 48*, 273–294. https://doi.org/10.1016/0167-2789(91)90088-Q
7. Chelton, D. B., Schlax, M. G., & Samelson, R. M. (2011). Global observations of nonlinear mesoscale eddies. *Progress in Oceanography, 91*, 167–216. https://doi.org/10.1016/j.pocean.2011.01.002
8. Lahiri, S. N. (2003). *Resampling Methods for Dependent Data*. Springer. https://doi.org/10.1007/978-1-4757-3803-2
9. CROCO. Technical documentation: *Grid and Coordinates*. https://croco-ocean.gitlabpages.inria.fr/croco_doc/model/model.grid.html
10. IOC, SCOR, & IAPSO. (2010). *The international thermodynamic equation of seawater – 2010: Calculation and use of thermodynamic properties*. Intergovernmental Oceanographic Commission, Manuals and Guides No. 56, UNESCO, 196 pp. https://www.teos-10.org/pubs/TEOS-10_Manual.pdf
