# Showing new listings for Monday, 14 December 2026
Auto update Star Formation & Molecular Cloud papers at about 2:30am UTC (10:30am Beijing time) every weekday.


阅读 `Usage.md`了解如何使用此repo实现个性化的Arxiv论文推送

See `Usage.md` for instructions on how to personalize the repo. 


Keyword list: ['star formation', 'star-forming', 'molecular cloud', 'interstellar medium', 'cloud', 'clump', 'core', 'filament', 'atomic gas', 'N-PDF']


Excluded: ['galaxies', 'galaxy cluster', ' AGN ', 'standard candle', 'X-ray binar', 'solar corona']


### Today: 17papers 
#### Do K-Dwarfs Really Stop Spinning Down? Insights from Zeeman Doppler Imaging of Hyades Stars
 - **Authors:** Federica Chiti, Jennifer L. van Saders, Marc H. Pinsonneault, Klaus G. Strassmeier, Ilya Ilyin, Oleg Kochukhov, Travis S. Metcalfe, Lyra Cao
 - **Subjects:** Subjects:
Solar and Stellar Astrophysics (astro-ph.SR)
 - **Arxiv link:** https://arxiv.org/abs/2612.17537

 - **Pdf link:** https://arxiv.org/pdf/2612.17537

 - **Abstract**
 Cool stars lose angular momentum over their lifetimes through magnetized winds, producing a tight relationship between rotation period and age. At intermediate ages (0.6-3 Gyr), however, K-dwarfs in open clusters show an apparent stalling in this spin-down, challenging the models gyrochronology depends on and exposing gaps in our understanding of angular momentum evolution in cool stars. Two hypotheses have been proposed: a large suppression in the surface braking torque or core-envelope recoupling. In this paper we present the first Zeeman Doppler Imaging (ZDI) maps of K-dwarfs in the stalling regime, reconstructed from LBT/PEPSI spectropolarimetry of Hyades stars. We find that dipole fields, the main drivers of magnetic braking, dominate the field morphology in all stars, including stalled K-dwarfs, with strengths that scale with Rossby number as expected. Stalled stars also show elevated starspot covering fractions, mirroring the enhanced activity previously reported in stalled Praesepe K-dwarfs. Combining ZDI-derived field strengths with X-ray-based mass-loss rates, we compute instantaneous braking torques that agree with standard model predictions across the full sample, including the stalling regime. We demonstrate that a low-torque explanation requires suppressing the torque by two to three orders of magnitude, unsupported by the data. Our results disfavor a suppressed braking torque as the cause of spin-down stalling, favoring a phenomenon related to internal angular momentum transport instead.
#### The Disintegrating Planet BD+05 4868 A b: Constraints on Planetary Mass, Companions, Escaping Gas, and Stellar Obliquity
 - **Authors:** Tait W. Oberg (Princeton University), Juan I. Espinoza-Retamal (Princeton University), Marc Hon (National University of Singapore), Joshua N. Winn (Princeton University)
 - **Subjects:** Subjects:
Earth and Planetary Astrophysics (astro-ph.EP)
 - **Arxiv link:** https://arxiv.org/abs/2612.17542

 - **Pdf link:** https://arxiv.org/pdf/2612.17542

 - **Abstract**
 We present high-resolution optical spectroscopy of BD+05 4868 A, the brightest known star with a disintegrating planet. The star's brightness makes possible several forms of spectroscopic characterization that have been difficult for the other objects in this class. From radial-velocity monitoring, we place a 5-sigma upper limit of 4.8 Earth masses on the planet's mass. We also identify a tentative 2.6-day signal that, if planetary, corresponds to a minimum mass of about 5.4 Earth masses and a near-2:1 commensurability with the disintegrating planet. During transits, the escaping dust cloud produces a Rossiter-McLaughlin anomaly, from which we infer a sky-projected obliquity of -6 +/- 33 degrees. We search for transit-specific absorption in the Na I D doublet, the Ca II near-infrared triplet, Fe I at 4377 Å, Mg I at 4572 Å, and O I at 7774 Å, but detect no excess absorption. The nondetections of Na I and Ca II are in tension with a simple photoionization-limited steady-state model based on the previously estimated rate of dust emission. A plausible explanation, though not unique, is that radiation pressure broadens the range of velocities in the gas, hindering spectroscopic detection.
#### The Real-Bogus Machine Learning Model for the Vera C. Rubin Observatory
 - **Authors:** Tatiana Acero-Cuellar, Eric C. Bellm, Federica B. Bianco, Bruno O. Sanchez, Masao Sako, Adi Inada, Harshit Rai
 - **Subjects:** Subjects:
Instrumentation and Methods for Astrophysics (astro-ph.IM); High Energy Astrophysical Phenomena (astro-ph.HE)
 - **Arxiv link:** https://arxiv.org/abs/2612.17547

 - **Pdf link:** https://arxiv.org/pdf/2612.17547

 - **Abstract**
 We present the machine learning reliability (Real/Bogus) model for the Vera C. Rubin Observatory. The model is a Convolutional Neural Network (CNN) that is applied to all image difference detections in the Rubin data. The model is trained as a binary Real/Bogus classifier, but in practice, it predicts a reliability score between 0 and 1 that indicates a higher probability that the detection is a true astrophysical event (Real=1) or an artifact (Bogus=0). The model's architecture is designed to meet the performance requirements for the reliability metric, as described in the observatory requirements documents. Additionally, since the computing of the reliability score is part of the Alert Production Pipeline, a light CNN was chosen such that the model's inference time does not prohibit the system from reaching the 60-second limit for alert delivery (24ms per detection). The model was trained initially using synthetic sources. Here, we also describe the Zooniverse Citizen Science Project, "Rubin Difference Detectives", that allows the inclusion of real astrophysical sources in the training data. We performed an exhaustive analysis to test and understand the performance of the model against random subsets of the Rubin detection cross-matched with genuine astrophysical sources and an information theory-driven analysis of how the CNN's internal representation relates to source catalog features.
#### A Performance-Portable, GPU-Accelerated Release of the GIZMO Code for Multi-Physics Astrophysical Simulations
 - **Authors:** Philip F. Hopkins, Michael Y. Grudic, Ulrich P. Steinwandel, Iryna S. Butsky, Jaeden Bardati
 - **Subjects:** Subjects:
Instrumentation and Methods for Astrophysics (astro-ph.IM); Cosmology and Nongalactic Astrophysics (astro-ph.CO); Astrophysics of Galaxies (astro-ph.GA); Plasma Physics (physics.plasm-ph)
 - **Arxiv link:** https://arxiv.org/abs/2612.17558

 - **Pdf link:** https://arxiv.org/pdf/2612.17558

 - **Abstract**
 We present a major new GIZMO code release, rewritten in C++ for performance-portability across CPU+GPU exascale architectures preserving GIZMO's flexibility in numerics+physics. The code is parallelized at all levels using KOKKOS to dispatch to different backends, and optimized for extreme dynamic-range massively multiphysics problems. We redesigned gravity trees, domain decomposition, neighbor searches, and every physics operation around new data structures and multiple-dispatch models that select on-the-fly between schemes, thread/team structures, CPU/GPU, and other options based on workload+loop structure, to flexibly accommodate simulations with deep timestep hierarchies. We describe algorithmic accelerations designed for these problems giving speedup factors up to $\sim 10^{9}$. We demonstrate strong+weak scaling to thousands of GPUs, with large speedups relative to legacy GIZMO even on the same hardware in extremely imbalanced multi-physics problems with timestep ranges exceeding $10^{8}$. The new code is fully public and open-source, including every physics module. We describe User Interface improvements, a new one-click python test-problem and analysis suite with $\sim100$ multiphysics tests and initial-condition builders. The port is physics-complete including: MHD+plasma physics, general relativity, multi-fluid/temperature systems, cosmic rays, particle-in-cell, dust/particulate dynamics, turbulent transport, non-equilibrium thermochemistry, radiation+neutrino transport, arbitrary (including Helmholtz/ANEOS/multi-material) equations-of-state, nuclear reaction networks, solid-body/elastic/plastic dynamics with damage/porosity/fracture models, galactic/star formation/stellar feedback (including FIRE), resolved sink-particle star formation (including STARFORGE), black hole growth/feedback, particle dark-matter, different cosmologies, and more.
#### SIG4: A Public SIDM Simulation Package Based on GADGET-4
 - **Authors:** Haoyu Sang, Demao Kong, Simeon Bird, Hai-Bo Yu
 - **Subjects:** Subjects:
Cosmology and Nongalactic Astrophysics (astro-ph.CO); Astrophysics of Galaxies (astro-ph.GA); High Energy Physics - Phenomenology (hep-ph)
 - **Arxiv link:** https://arxiv.org/abs/2612.17603

 - **Pdf link:** https://arxiv.org/pdf/2612.17603

 - **Abstract**
 We present SIG4, a new self-interacting dark matter (SIDM) simulation module implemented in Gadget-4. SIG4 adopts a modified cumulative-probability neighbor-sampling algorithm, a root-worker parallelization framework for multi-rank execution, and a stochastic scheme to account for multiple scattering events involving a single particle within one timestep. It supports both constant and velocity-dependent scattering cross sections. We validate SIG4 against analytical predictions and existing SIDM simulations. For velocity-dependent cross sections, SIG4 can be up to one order magnitude faster than an existing SIDM implementation based on Gadget-2. We find that halo evolution depends not only on the total scattering rate but also on the choice of scattering partners. We further investigate the impact of multiple scatterings on energy conservation and find that it depends on the multiple-scattering tolerance, particularly during deep core collapse. These results highlight the importance of neighbor selection and multiple-scattering treatment in N-body SIDM simulations. The SIG4 simulation package provides an efficient tool for studying SIDM across a broad range of models and halo mass scales and is publicly available at this https URL.
#### Detecting Clouds with Night-Sky-Brightness Photometers
 - **Authors:** Emilio E. Falco
 - **Subjects:** Subjects:
Instrumentation and Methods for Astrophysics (astro-ph.IM); Instrumentation and Detectors (physics.ins-det)
 - **Arxiv link:** https://arxiv.org/abs/2612.17608

 - **Pdf link:** https://arxiv.org/pdf/2612.17608

 - **Abstract**
 Ground-based night-sky-brightness photometers are widely used to monitor light pollution, and the same time series can be used to flag cloud cover. We evaluate a sliding-window $\chi^2$ statistic, the summed squared residuals of the readings in a moving window about a locally linear fit, used by the Dark Sky Network in the southwestern United States, against an independent reference: the NOAA GOES-18 ABI-L2-ACM clear-sky mask, matched reading by reading at five site/instrument combinations. At the established threshold $\chi^2=0.009$, Sky Quality Meter $\chi^2$ agrees with GOES-18 for 86--88\% of readings at sites with substantial artificial skyglow (sensitivity 0.86--0.93), but misses 45\% and 62\% of satellite-cloudy readings at the two darkest sites, and a receiver-operating-characteristic analysis shows that a lower threshold would not close the gap. GOES-18 cloud-top retrievals show that 81--96\% of the misses at each of three sites are high (median top 8.7--9.8~km), ice-phase cloud, mostly optically thin (median optical depth 0.3--0.9) cirrus; a single persistent cirrus deck can go unregistered for an entire night...
#### The HI mass function and overdensity across the obscured part of the Vela Supercluster
 - **Authors:** S. H. A. Rajohnson, R. C. Kraan-Korteweg, L. Staveley-Smith, K. Said, S. Kurapati, P. Serra
 - **Subjects:** Subjects:
Astrophysics of Galaxies (astro-ph.GA); Cosmology and Nongalactic Astrophysics (astro-ph.CO)
 - **Arxiv link:** https://arxiv.org/abs/2612.17640

 - **Pdf link:** https://arxiv.org/pdf/2612.17640

 - **Abstract**
 The obscured core of the Vela Supercluster (VSCL), located close to the direction of the Local Group (LG) residual bulk flow, is a likely candidate to contribute to the nearby gravitational field. We use HI detections from two deep blind MeerKAT surveys that together cover the Zone of Avoidance (ZOA) within $|b| \lesssim 6.5^{\circ}$ to derive the first deep interferometric HI mass function (HIMF) and quantify the hidden overdensity associated with the VSCL. The combination of sensitivity and redshift coverage substantially extends previous HI studies of the Galactic Plane and enables the first HIMF robust determination of this region. The derived HIMFs are in good agreement with the Arecibo Legacy Fast ALFA (ALFALFA) HIMF, demonstrating that the MeerKAT observations provide an unbiased census of the gas-rich galaxy population despite the extreme Galactic foreground. Using both HI mass densities and galaxy number densities, we identify a two-core structure emerging at the isodensity contour $1+\delta > 2.5$, three hidden peaks within the two VSCL walls in the inner ZOA, with HI mass overdensities of $1+\delta \approx 2$ and peak galaxy overdensities of $1+\delta \approx 3$. Our observations and analysis provide new insights into the crossing of the VSCL walls across the ZOA, substantiating the reality of their connections with the higher latitude cores identified in the Vela-Banzi reconstruction. The HI-derived mass distribution further provides a direct measurement of a modest lower-limit to the mass enclosed by the structures crossing the ZOA.
#### Transit Least Squares 2.0 with simultaneous GP detrending: A fast and sensitive transit search
 - **Authors:** Michael Hippke, René Heller
 - **Subjects:** Subjects:
Earth and Planetary Astrophysics (astro-ph.EP); Instrumentation and Methods for Astrophysics (astro-ph.IM)
 - **Arxiv link:** https://arxiv.org/abs/2612.17665

 - **Pdf link:** https://arxiv.org/pdf/2612.17665

 - **Abstract**
 Transit searches in stellar light curves are limited by stellar variability. Detrending filters applied before the search absorb part of the transit signal. Jointly modelling the variability and the transit avoids this loss, but has been considered too expensive for routine use. Our goal is a transit search that marginalises over stellar variability as fast as a conventional search on CPUs and GPUs, benchmarked against existing algorithms. We model the light curve as a Gaussian process (GP) baseline, a limb-darkened transit of free depth, and white noise, and evaluate the likelihood-ratio periodogram with the GP integrated out. With celerite-type kernels, we whiten data and templates in O(N) operations, derive the post-transit contribution of each transit from an explicit formula, and combine single events on the period and duration grids of Transit Least Squares (TLS). We use the simulated PLATO light curves of Talens et al. (2026). TLS 2.0 with simultaneous GP detrending recovers 62.7% of the 4000 injected planets (of 0.5-2 Earth radii, many of them too shallow to be found even without stellar variability), outperforming every single-configuration method, matching the six-window union of CETRA (62.6%), and approaching the unpublished umbra union (65.5%). Our algorithm is also the fastest tested. A two-year, 25 s PLATO light curve ($2.5\times10^6$ points) takes 81 s on one CPU core, 13 s on 16 cores, and about 2.5 s on a consumer GPU, compared to 12 min for CETRA, 13 min for BLS, 2 h for umbra, and years for nuance. The first year of the first PLATO long-pointing field can thus be searched in less than a day on one consumer GPU. Marginalising over stellar variability during a transit search is no longer computationally prohibitive. Both CPU and GPU implementations are released in TLS 2.0.
#### Dark Matter Polytonality: Signatures of Fractional Self-Interacting Dark Matter on Halo Structure
 - **Authors:** Shahed Shayan Arani, Sandip Roy, Ethan O. Nadler
 - **Subjects:** Subjects:
Cosmology and Nongalactic Astrophysics (astro-ph.CO); Astrophysics of Galaxies (astro-ph.GA); High Energy Physics - Phenomenology (hep-ph)
 - **Arxiv link:** https://arxiv.org/abs/2612.17819

 - **Pdf link:** https://arxiv.org/pdf/2612.17819

 - **Abstract**
 Many dark matter (DM) theories allow for non-gravitational interactions between DM particles. Such self-interacting dark matter (SIDM) models are a compelling alternative to collisionless, cold dark matter (CDM). SIDM models are typically characterized by a cross section per unit mass $\sigma/m$, which determines whether inner DM halos thermalize into constant-density cores or retain CDM-like cusps. However, theories of multi-component dark sectors motivate a more general formulation. Here, we propose that a fraction $f_{\rm SIDM}$ of the DM self-interacts appreciably on halo scales, while the remainder is collisionless; we refer to this scenario as fractional self-interacting dark matter (fSIDM). We study the case where the SIDM & CDM species do not appreciably interact with each other and the SIDM component remains in the core-forming phase of gravothermal evolution. We derive the Jeans equation governing fSIDM systems, accounting for the adiabatic gravitational backreaction between the SIDM & CDM components. We validate our predictions against novel two-species $N$-body simulations run with GIZMO, finding that halo density and velocity dispersion profiles agree at the $\lesssim 10\%$ level. We show that inner halo structure is sensitive to both $f_{\rm SIDM}$ and $\sigma/m$. In particular, for $f_{\rm SIDM} \lesssim 0.6$ ($f_{\rm SIDM} \gtrsim 0.6$) the logarithmic slope of the total density profile at $100~\mathrm{pc}$ is steeper (shallower) than $-1/2$; thus, varying $f_{\rm SIDM}$ yields inner density profiles that smoothly interpolate between cored and cuspy solutions. Using this framework, we recast an SIDM bound from the inner density of the Draco dwarf galaxy into a conservative two-dimensional fSIDM constraint, finding that upper limits on $\sigma/m$ from core formation vanish for $f_{\rm SIDM} \lesssim 0.4$ at $95\%$ confidence.
#### Magnetars born late: a common mechanism for double-peaked stripped-envelope supernovae
 - **Authors:** Rachid Ouyed (Department of Physics and Astronomy, University of Calgary, Alberta, Canada)
 - **Subjects:** Subjects:
High Energy Astrophysical Phenomena (astro-ph.HE)
 - **Arxiv link:** https://arxiv.org/abs/2612.17829

 - **Pdf link:** https://arxiv.org/pdf/2612.17829

 - **Abstract**
 A few stripped-envelope supernovae (SNe) show two peaks, weeks to months apart. A double nickel distribution, circumstellar interaction, and fallback accretion do not account for the group; a central engine that strengthens months later has been invoked for individual events, but no cause for such a strengthening is known. We propose a physical cause and a unifying mechanism: the delayed conversion of a massive neutron star (NS; mass above 2 solar masses) to a highly magnetized hybrid star (HS), a QCD magnetar, whose surface field is set by the size of its ferromagnetic quark core (core field about 10^17 G). NS spin-down and/or nickel power the first peak; HS spin-down powers the second. With the conversion as the only change, the model reproduces the light curves of the clearly double-peaked SN 2021uvy, SN 2022hgk, SN 2023aew, SN 2020fvm, SN 2019cad, and SN 2022xxf; SN 2022xxf alone needs circumstellar interaction at its second maximum, and only about 0.01 solar masses of circumstellar material. The fits place the conversion about 30 to 110 days after the explosion. We attribute this delay to a NS born just below the central density at which its core converts at once: the star reaches that density as it spins down or, if it rotates slowly, waits for quark matter to nucleate. Few NSs are born that close to this density, which makes such events rare. The delays would then constrain the nucleation of quark matter, and the fields of the QCD magnetars would constrain the ferromagnetic phase and how far above the deconfinement density the conversion takes place.
#### Deep H$α$ imaging of Stephan's Quintet: Extended Diffuse Ionized Gas in the Compact Galaxy Group
 - **Authors:** Michitoshi Yoshida, Masafumi Yagi, Yutaka Komiyama
 - **Subjects:** Subjects:
Astrophysics of Galaxies (astro-ph.GA)
 - **Arxiv link:** https://arxiv.org/abs/2612.17874

 - **Pdf link:** https://arxiv.org/pdf/2612.17874

 - **Abstract**
 We present deep Subaru/Suprime-Cam H$\alpha$+[NII], $B$-band, and $R_{\rm C}$-band imaging of Stephan's Quintet (HCG~92), providing a wide-field view of the warm ionized gas associated with the compact galaxy group. The observations reveal that the well-known shock ridge, the bridge connecting NGC~7319 and the ridge, the prominent star-forming regions, SQ-A and SQ-B, and numerous compact star-forming knots are embedded within a much larger network of diffuse and filamentary ionized gas. Several ionized gas clouds and knots coincide with blue stellar populations seen in the $B-R_{\rm C}$ color maps, indicating ongoing star formation within stripped gas complexes. We confirm a close spatial correspondence between the ionized gas and molecular gas traced by ALMA. The faint H$\alpha$ emission closely follows the distribution of warm H$_2$ and diffuse X-ray emission, including regions well beyond the brightest shock features. These correlations indicate that ionized, molecular, and hot gas components coexist throughout much of the intragroup medium. The total H$\alpha$ luminosity of the ionized structure, excluding the central region of NGC~7319, is estimated to be $9.2 \times 10^{41}$ erg~s$^{-1}$. Broadband imaging further reveals detailed stellar structures, including tidal tails, spurs, shells, and color variations associated with different stellar populations.
#### The Mass Distributions and Metallicity Dependence of Sub-Neptunes and Super-Earths
 - **Authors:** Di-Chang Chen, Fei Dai, Bo Ma, Shang-Fei Liu, Cong Yu
 - **Subjects:** Subjects:
Earth and Planetary Astrophysics (astro-ph.EP)
 - **Arxiv link:** https://arxiv.org/abs/2612.18249

 - **Pdf link:** https://arxiv.org/pdf/2612.18249

 - **Abstract**
 The origin of the radius valley separating rocky super-Earths from lower-density sub-Neptunes remains a central question in planet formation. It is still unclear whether planets on either side of the radius valley exhibit distinct mass distributions and how their masses depend on stellar metallicity. We compile a sample of 65 planets with reliable masses from radial velocity measurements and the stellar parameters are extracted from the SWEET-Cat homogeneous sample. We find that sub-Neptunes have systematically higher characteristic planet-to-star mass ratios than super-Earths at a significance of about 4.5 sigma, after accounting for the dependence on stellar metallicity. Our analyses also reveal tentative evidence for a positive correlation between the stellar metallicity and the planet-to-star mass ratios of sub-Neptunes, with a confidence level of about 3.1 sigma. In a conservative robustness test that simultaneously excludes hot Neptunes and potentially problematic planets, the statistical significances of the characteristic mass difference and the mass-metallicity correlation reduce to about 3.0 sigma and 1.7 sigma, indicating that larger samples are needed to better constrain these findings. The systematically higher characteristic masses of sub-Neptunes, together with the tentative mass-metallicity trend, suggest that they may represent stalled giant-planet cores whose runaway gas accretion was interrupted or the products of giant impacts.
#### MeerKAT's discovery of a radio emitting bubble around the pulsating ULX NGC 1313 X-2
 - **Authors:** C. Salvaggio, S. E. Motta, I. Mariani, R. Soria, P. Atri, R. P. Fender, A. Belfiore, A. Wolter, C. Pinto, R. Amato, E. Ambrosi, S. Caserta, M. Imbrogno
 - **Subjects:** Subjects:
High Energy Astrophysical Phenomena (astro-ph.HE)
 - **Arxiv link:** https://arxiv.org/abs/2612.18515

 - **Pdf link:** https://arxiv.org/pdf/2612.18515

 - **Abstract**
 Context. Huge extended structures, emitting in optical, radio, or X-rays, are observed around some ultraluminous X-ray sources (ULXs). Most of them are consistent with shock-ionised bubbles, originating from the interaction of powerful outflows with the surrounding environment. Aims. Here, we present the first detection of a radio bubble around the pulsating ULX NGC 1313 X-2. Methods. We detected the bubble thanks to the analysis of an archival MeerKAT dataset. We characterised the bubble morphology and applied two different methods (the standard bubble theory and a self-similar jet model) to estimate the feedback of the ULX on its environment and the bubble age. Results. The bubble emission is most-likely dominated by thin synchrotron emission. A bright hotspot region is visible in the bubble, which we suggest to originate from the site where the outflows impact the interstellar medium (ISM), causing enhanced radio emission. The mechanical power, needed to form the observed extended structure, is of the order of 10^(37-38) erg/s or 10^(39) erg/s, depending on the outflow nature, respectively, a collimated jet or a larger opening angle wind. We estimated the bubble age to be of a few Myr, consistent with the ages found in other ULX bubbles. Conclusions. The bubble around NGC 1313 X-2 contains a large amount of energy, comparable with the energy in the Galactic structures around accreting black holes. Bubbles are important to understand ULX feedback on the surrounding ISM, especially considered that many are powered by neutron stars. Only a small sample of bubbles have been studied in the radio, thus, given also the strong dependence on models and assumptions when quantifying the ULX output, it is important to extend such studies to more sources.
#### No recent long-lived habitable states on Venus due to spin-climate interaction
 - **Authors:** Andrea M. Salazar, Robin Wordsworth
 - **Subjects:** Subjects:
Earth and Planetary Astrophysics (astro-ph.EP)
 - **Arxiv link:** https://arxiv.org/abs/2612.18527

 - **Pdf link:** https://arxiv.org/pdf/2612.18527

 - **Abstract**
 Venus could have been habitable with surface liquid water for up to four billion years if it always had a slow rotation that promoted strong cloud cover. However, atmospheric evolution can affect spin through the atmospheric thermal tide, and past habitable periods could therefore drive Venus into a spin state different from that observed today. This coupling between climate and rotation rate has not been considered in previous studies of Venus's habitability history. Here we show using a coupled atmospheric tide and spin evolution model that the strong atmospheric thermal tide generated by a habitable atmosphere pushes the planet into a rapidly rotating regime with weak cloud cover, inducing a runaway greenhouse. In the model, the duration of the habitable state decreases the later it begins, as a brighter Sun requires progressively slower rotation to maintain habitability. The maximum duration is 300 million years if Venus's initial rotation rate was slow and habitability started soon after formation. Only planets with initial rotation periods longer than 4 days reached a modern Venus spin state within the age of the Solar System, suggesting a giant impact slowed Venus's rotation during formation. Our results suggest that if Venus had a habitable state, it was early in its history and short-lived. They also imply that Venus-like exoplanets around Sun-like stars are unlikely to be observed in a habitable state.
#### ATLASGAL-selected massive clumps in the inner Galaxy XII. Detection of multiply deuterated ammonia
 - **Authors:** Survi Kumari, Agata Karska, Friedrich Wyrowski, Andrea Giannetti, James S. Urquhart, Arshia M. Jacob, Thushara Pillai, Peter Schilke
 - **Subjects:** Subjects:
Astrophysics of Galaxies (astro-ph.GA)
 - **Arxiv link:** https://arxiv.org/abs/2612.18573

 - **Pdf link:** https://arxiv.org/pdf/2612.18573

 - **Abstract**
 Detection of deuterated molecules toward significant samples of high-mass star-forming clumps opens up the opportunity to investigate their diagnostic value and to search for multiply deuterated species (NHD2 and ND3) to constrain the underlying chemistry. We aim to detect multiply deuterated ammonia and quantify the ammonia deuterium fractionation (D_frac) toward a representative sample of high-mass clumps in the inner Galaxy, and to search for trends with clump properties and evolutionary stages. We study APEX FLASH+ spectra of 16 high-mass clumps of various luminosities and evolutionary stages in the ortho- and para- lines of NH2D and NHD2 and the meta- line of ND3, at an angular resolution of ~19 arcsec (0.14 to 0.37 pc). All sixteen targets show emission in both ortho- and para-NH2D, four sources show additional ortho-NHD2 emission, and two show para-NHD2. All three deuterated isotopologues of ammonia, including meta-ND3, were detected for the first time toward one massive clump (G014.34-00.64). The column density ratio of NH2D to archival NH3 ranges from 0.03 to 0.68, with the highest values seen for protostellar/YSO clumps, and a sample mean of 0.22 +/- 0.05. The mean ratios NHD2/NH2D of 0.148 +/- 0.024 (three sources) and ND3/NHD2 of 0.011 +/- 0.005 (single source) are comparable with those in low-mass star-forming regions. D_frac of NH3 shows no statistically significant correlation with the luminosity-to-mass ratio, which traces evolutionary stage. The detections provide new constraints for astrochemical models of massive clumps. The absence of a strong correlation indicates that the fractionation is sensitive to local physical conditions and should be used with caution as an evolutionary tracer in high-mass environments.
#### When stellar density traces age: Protoplanetary discs in Orion, Sco-Cen and Taurus
 - **Authors:** Jesus Salgado
 - **Subjects:** Subjects:
Earth and Planetary Astrophysics (astro-ph.EP); Solar and Stellar Astrophysics (astro-ph.SR)
 - **Arxiv link:** https://arxiv.org/abs/2612.18684

 - **Pdf link:** https://arxiv.org/pdf/2612.18684

 - **Abstract**
 Protoplanetary discs are often rarer where young stars are crowded, and this is read as a sign that close encounters or the ultraviolet light of massive stars destroy them. But associations are mixtures of populations of different ages, and disc fractions fall steeply with age. With Gaia DR4 densities relative to each star's surroundings in three dimensions and infrared disc censuses, we find that the correlation between relative density and disc occurrence reverses sign between regions: discs are rarer in the dense parts of Orion, whose dense cores are older, and commoner in those of Sco-Cen, whose dense parts are its youngest. To tell age from environment we ask which relation, measured in one region, predicts the discs of another. The age dependence of disc fraction measured in Orion, transferred to Sco-Cen with its slope fixed in a test specified before the Sco-Cen disc data were examined, improves the predictions for 24 of its 29 subgroups. It persists in a check made afterwards that excludes Upper Scorpius (17 of the remaining 20 subgroups). Orion's relative-density dependence, transferred in the same way, makes the predictions worse across Sco-Cen. In Taurus, whose tested subgroups are only 1.3-3.4 Myr old, Orion's age slope is too steep. In Orion and Upper Scorpius, where environmental histories can be reconstructed, none of the quantities tested (present and past densities, encounter rates and far-ultraviolet doses) predicts the loss of strong inner discs. These results concern strong inner discs after gas expulsion; they do not exclude disc loss in the embedded phase, or environmental effects on disc masses, sizes and outer discs. Apparent environmental effects on discs, as on planetary systems, can be the age structure of the populations compared, and transferring a relation from one region to another is a simple test that tells the two apart.
#### Conditional random field sampling for high-redshift extensions of lightcone simulations with application to CMB lensing
 - **Authors:** Lorenzo Fusari, Niall Jeffrey, Benjamin Joachimi
 - **Subjects:** Subjects:
Cosmology and Nongalactic Astrophysics (astro-ph.CO)
 - **Arxiv link:** https://arxiv.org/abs/2612.18793

 - **Pdf link:** https://arxiv.org/pdf/2612.18793

 - **Abstract**
 We present a conditional sampling method that extends an N-body simulation-based lightcone with lognormal matter shells up to last scattering, which enables accurate modelling of lensing by the cosmic microwave background (CMB). N-body lightcones that reach high redshift by replicating a simulation box repeat structures along the line of sight, which affects lensing statistics. At high redshift, however, the matter field is close to lognormal, and current CMB lensing analyses rest mainly on two-point statistics. Each new shell is drawn conditionally on the preceding shells within a chosen comoving correlation length, so that large-scale structure continues across the boundary. We validate the method on the Gower Street simulation suite, which samples hundreds of cosmologies. We keep its N-body shells up to $z \approx 2$, the range of the galaxy surveys the suite was designed for, and generate the shells beyond. The mean convergence power spectrum bias is consistent with zero ($-0.11\% \pm 0.15\%$ across a 60-simulation validation sample spanning $\sigma_8 \in [0.42, 1.26]$) over the multipole range $20 \leq \ell \leq 1500$. The method adds CMB lensing maps to existing simulation suites at a cost of about 15 CPU core-hours per realisation. The resulting lightcones share their low-redshift matter with the galaxy lensing maps of the same simulations, supporting joint galaxy and CMB lensing analyses, including simulation-based inference. With this paper we release the CMB lensing convergence maps of the $\sim$500 Gower Street simulations, together with the code.


by olozhika (Xing Yuchen). 


2026-12-14
