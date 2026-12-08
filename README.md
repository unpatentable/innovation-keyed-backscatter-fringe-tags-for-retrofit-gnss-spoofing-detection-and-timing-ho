# Keyed Backscatter Fringe Tags for Retrofit GNSS Spoofing Detection and Timing Holdover

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [RF Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=rf-technologies)

---

### Why We Invented This Technology
GPS/GNSS signals arrive weaker than background noise, and jamming and spoofing have moved from rare military events to daily ones: industry reports (figures from memory, not re-checked in this session) put spoofing-affected flights at roughly 1,500 per day by 2024, and IATA reported signal-loss events up about 220% between 2021 and 2024. Those who suffer are airline passengers, ship crews, emergency callers whose location fix fails, and the billions of people whose phone networks, power grids and payment systems take their timing from the same unauthenticated signal; a 2019 RTI study put a US outage at about $1 billion per day, and a UK study put a week-long outage at roughly £7.6 billion. Nobody owns the fix because receivers are bought on cost, the harm falls on third parties, and spoofers get cheaper each year (software-defined radios under $300); the window closes over roughly 5-10 years as billions more unprotected receivers ship into cars, drones, grid equipment and phones with 10-20 year service lives.

### The Innovation
## Abstract
Small coin-cell-powered modulated scatterers ("fringe tags") are placed 15–30 cm from an existing GNSS antenna, with no cable or electrical connection. Each tag re-radiates incident satellite signals with a keyed four-state phase rotation. The resulting weak ghost makes every satellite's reported C/N0 and carrier phase ripple by roughly ±0.4 dB and ±1.5 mm. Lock-in demodulation of these standard observables against the key yields, per satellite and per tag, an interferometric phasor fixed by arrival direction. Authentic satellites give a predictable spread of phasors; a single-emitter spoofer gives one common phasor. Per-satellite verdicts gate a journaled clock discipline, so fixed timing equipment keeps time from as few as one verified satellite.

## Background & Prior Work
Direction-of-arrival diversity is the strongest non-cryptographic spoofing test, but current implementations are costly or intrusive:
- **Arrays:** multi-element antennas need several RF chains.
- **Mechanical motion:** Psiaki, Powell and O'Hanlon (ION GNSS+ 2013; US 9,958,549) articulate the antenna; a 2024 Sensors paper rotates it.
- **Switched polarisation:** McMilin et al. (ION GNSS+ 2014) redesign the antenna in the RF path.
- **ESPAR antennas:** Taillefer et al. (2005) estimate direction by pattern switching, but this replaces the antenna and perturbs the main signal.
- **Power checks:** AGC monitoring (Akos, 2012) misses power-matched attacks.
- **Inline firewalls:** products such as Microchip BlueSky are priced for infrastructure sites, not mass-market devices.
- **Galileo OSNMA:** authenticates data, not arrival geometry, and needs new firmware.

Here nothing moves, nothing is inserted in the RF path, and antenna and receiver hardware are unchanged. The second interferometer element is a detached passive scatterer. The interferometric phase is read from outputs the receiver already reports.

## Competitive Landscape & Strategic Edge
Septentrio (AIM+), u-blox, infiniDome (GPSdome), Microchip and Safran sell protection as new receivers, null-steering front ends or inline appliances. Each requires replacing hardware or cutting the coax. Academic work treats a nearby scatterer as multipath to suppress, and treats backscatter as a communication technique. The blind spot is that a deliberately modulated scatterer converts multipath into a keyed, direction-encoding measurement channel that any receiver already digitises. The edge is cost and reach: an estimated bill of materials under $15 for three tags, software-only integration, and no RF-path change that would require recertifying installed equipment. Passive re-radiation stays below incident satellite power, easing regulatory exposure.

## Core Concept
**Principle.** Place the receiving antenna at the origin and tag k at b_k (|b_k| = r_k). For satellite i with line-of-sight unit vector u_i, the antenna output is

a_i(t) = A_i [1 + Σ_k g_ik e^{j(ψ_ik + θ_k(t))}], with ψ_ik = (2π/λ)(b_k·u_i − r_k) + φ_k(u_i)

- g_ik ≪ 1 is the ghost-to-direct amplitude ratio.
- θ_k(t) ∈ {0°, 90°, 180°, 270°} is the tag's keyed reflection phase.
- φ_k is a calibratable pattern phase.

To first order the receiver reports ΔC_i = 8.686 Σ_k g_ik cos(ψ_ik + θ_k) dB and Δφ_i = Σ_k g_ik sin(ψ_ik + θ_k) rad. The tag is thus the second element of an interferometer whose "cable" is free space and whose output is multiplexed onto the receiver's own observables. A spoofer radiating all PRNs from one antenna at u_s forces ψ_ik = ψ_sk for every i.

**Tag hardware.**
- **Element:** a resonant L1 element (25 mm ceramic RHCP patch or 9 cm printed dipole).
- **Phase states:** the feed enters a sub-µA CMOS SP4T switch (ADG904 class) selecting four reflective stubs of electrical length 0, λg/8, λg/4 and 3λg/8.
- **Keying:** a microcontroller with a 32.768 kHz crystal steps θ_k every dwell T_d, following a balanced pseudo-random sequence from a 128-bit keyed generator. T_d is 2 s for 1 Hz receivers and 0.2 s for 10 Hz.
- **Power:** estimated average draw is below 20 µW, giving multi-year life on a CR2032 or a 1 cm² solar cell.
- **Mounting:** three tags clip onto a bracket at unequal radii (0.15, 0.19, 0.24 m), 120° apart in azimuth, raised 20–40° above the antenna horizon.
- **Link budget (estimate):** (λ/4πr)² is −20 to −26 dB; gains, polarisation and switch loss add −5 to −8 dB. Ghosts are therefore 25–34 dB below the direct signal, so g = 0.02–0.056.
- **Design target:** g ≈ 0.05 gives ripple of ±0.43 dB and ±1.5 mm (5 ps), negligible for code positioning and timing.

**Lock-in estimation.**
1. Acquire each tag's sequence epoch by sliding correlation of C/N0 against the keyed sequence, as in code acquisition, then track crystal drift. Wired or BLE synchronisation is optional.
2. Over N samples compute the fringe phasor ẑ_ik = (2/N) Σ_n (ΔC_i[n]/8.686) e^{−jθ_k[n]}, which converges to g_ik e^{jψ_ik}. The image term vanishes because e^{−j2θ} averages to zero over a balanced four-state sequence.
3. Where carrier phase is available, form between-satellite single differences to remove receiver clock jitter. Demodulate identically and multiply by j; this estimates phasor differences.

With σ_C ≈ 0.75 dB per sample (estimate including 1 dB quantisation), each phasor component has standard deviation (σ_C/8.686)√(2/N) = 0.011 at N = 120. That is SNR ≈ 4.5 per satellite-tag pair at g = 0.05. Estimated latency is 1–5 minutes from integer-dB C/N0, and 2–20 s from carrier phase at 1–10 Hz with about 2 mm noise.

**Decision.**
- **Prediction:** p_ik = c_k(u_i) e^{j(2π/λ)(b_k·u_i − r_k)}, where c_k is a complex calibration map learned by self-survey over one sidereal day of healthy operation, or in a chamber.
- **Global test:** Λ = Σ|ẑ_ik − p_ik|²/σ² − Σ|ẑ_ik − z̄_k|²/σ², with z̄_k the across-satellite mean. Λ above threshold declares single-direction spoofing.
- **Per-PRN test:** |ẑ_ik − p_ik| > 3σ on two or more tags marks that PRN untrusted, covering partial attacks.
- **Detectability index:** D = Σ|p_ik − p̄_k|²/σ² is computed from the almanac. Integration extends until D ≥ 25, so clustered constellations lengthen the test instead of raising false alarms.
- **Jammer bearing (optional):** a dominant interferer's power ripples too, adding a common-mode phasor −g e^{jψ_Jk} to all satellites. The unequal radii resolve fringe ambiguity to give a coarse bearing.

**Trust layering.**
- Only verified PRNs enter the PVT solution.
- A fixed site in position-hold mode keeps time from one verified satellite, using clock offset = pseudorange − known range − corrections.
- Oscillator steering is journaled. On alarm, corrections applied since the last verified epoch are rolled back and the oscillator coasts on its pre-attack frequency estimate.
- Alarms leave through an API, relay or SNMP. Closed legacy equipment uses a companion witness module (a commodity GNSS chip plus microcontroller) inside the same tag field.

**UAS synthesis and embodiments.** Rotor blades on rotorcraft and UAS scatter GNSS signals periodically, a recognised nuisance. Flight controllers suppress rotor-synchronous disturbances with notch filters driven by ESC RPM telemetry. This concept inverts both ideas: a synthetic electronic "blade" with a known keyed phase, and synchronous detection that extracts the modulation.

Primary embodiments:
- Fixed timing antennas at cell sites and substations.
- UAS and vehicle GNSS masts. The autopilot drives tags from GPIO and rotates u_i into the body frame using its attitude estimate. The equal-phasor test needs no attitude.

Optional embodiments:
- Reflection-amplifier tags (+10–15 dB) for faster detection. Risk: oscillation and re-radiator regulation.
- Phone-case tags. Risk: hand proximity alters calibration.

## Physics & Logical Feasibility
The mechanism is linear superposition of a direct wave and a weak scattered wave. No energy is added; the tags are passive.
- **Far field:** the distance for λ/2 elements is 2D²/λ ≈ 9.5 cm, shorter than the 15 cm minimum spacing. Residual near-field phase is absorbed by calibration.
- **Tracking:** phase steps of 3° or less are far inside PLL pull-in.
- **Multipath:** unmodulated structural scattering is static multipath, with code bias bounded by about g × excess path ≈ 1.5 cm.
- **Neighbours:** a ghost reaching another receiver 10 m away suffers a further −56 dB of path loss.

Assumptions:
- The receiver exposes per-satellite C/N0 at 1 Hz or faster, with an estimator time constant no longer than the dwell.
- The attacker has fewer transmit directions than tracked satellites.
- Tag geometry is rigid relative to the antenna.

## Implementation Readiness & Key Constraints
All parts are catalogue items. The roadmap is an estimate:
- **Months 0–6:** tag PCB and stub tuning; measure g and c_k in an anechoic chamber.
- **Months 6–12:** lock-in and GLRT software for u-blox UBX, Android GnssMeasurement and PX4/ArduPilot; live-sky false-alarm campaign.
- **Months 12–18:** single-emitter simulator tests in a shielded chamber, since radiated outdoor spoofing needs authorisation; timing-server and witness-module integration.

Estimated cost is $0.5–0.8M, within the ceiling.

Dependencies:
- C/N0 estimator smoothing varies between chipsets and must be characterised.
- Radomes, ice and nearby metal shift calibration, requiring periodic self-survey.
- Key provisioning must be simple, for example a QR code on the tag.

## Utility & Purpose
The system gives installed receivers a direction-of-arrival authenticity test without replacing antennas, receivers or cabling. Beneficiaries:
- Cellular base stations and grid substations that need trusted timing.
- Maritime and general-aviation receivers.
- Emergency-service vehicles.
- UAS, which already fly mass-market receivers and are frequent spoofing victims.

It distinguishes jamming from spoofing, identifies which satellites remain trustworthy, and prevents a spoofer from steering the local oscillator. Holdover therefore starts from an uncontaminated state. The system does not create a new time source. It preserves the integrity of the existing one and of any verified satellites.

## Potential Applications & Impact
- **Timing sites:** bracket kits for rooftop timing antennas.
- **UAS:** tags integrated on GNSS masts and driven by open-source autopilots.
- **Vehicles and vessels:** aftermarket pucks.
- **Monitoring:** low-cost interference stations that report jammer bearing using C/N0 alone.
- **Research:** the modulated scatterer acts as an in-situ probe of antenna phase patterns and multipath, borrowing the modulated scatterer technique from antenna metrology.

Longer term, keyed scatterers could be built into antenna radomes at near-zero cost, making arrival-geometry verification a default property of antennas. The same lock-in principle extends to L5/E5a tags and other signals of opportunity. Open publication keeps this retrofit path available to all receiver vendors and open-source communities.

## Market/Adoption Feasibility (If Applicable)
A three-tag kit is estimated below $15 in materials, and software is a host-side library. Adoption barriers:
- Access to per-satellite observables on closed equipment, which the witness module mitigates.
- Installer trust in calibration.
- Conservative telecom and utility procurement.

Enablers:
- Raw-measurement APIs on Android.
- Open UBX and RTCM outputs.
- Open-source autopilots.
- Rising regulatory attention to GNSS interference in aviation and telecom synchronisation.

Because the RF path is untouched, operators can trial the kit without service interruption. No per-unit licensing or network subscription is required.

## Risk & Counterarguments
- **Low C/N0 resolution:** heavy smoothing or coarse C/N0 can stretch detection to several minutes, too slow for fast vehicles without carrier phase.
- **Multi-emitter attacks:** an attacker placing emitters in many directions, for example on drones, weakens the test.
- **Key recovery:** a sophisticated attacker could illuminate the tags to read their state and synthesise per-PRN ripple. The key raises that bar but does not remove the risk.
- **Calibration drift:** drift, obstruction or water films may raise false alarms.
- **No direct signal:** ghosts vanish when direct signals are blocked.
- **Regulation:** passive scatterers appear outside repeater rules, but national confirmation is needed. Amplified tags carry real regulatory risk.

## Open Questions & Future Research Directions
- Measured g and calibration stability across temperature, rain and icing.
- Optimal tag count, radii and sequences for worst-case constellation geometry.
- Behaviour in strong natural multipath.
- Dual-band L1/L5 tags.
- Faster keyed sequences for receivers with 10–20 Hz raw output.
- Fusion with OSNMA and AGC tests.
- Quantified resistance to tag-state interrogation.
- Whether fringe phasors can yield platform heading as a by-product.
- Witness-module designs that trip a legacy receiver into native holdover.
- Phone-case feasibility under hand loading.
- A standardised open tag-key and observable format for interoperability.

## Novelty Threshold Justification
**Medium Novelty.** The discriminator (single-direction arrival) is established. What is new is the measurement architecture, which fuses backscatter modulation, GNSS reflectometry and UAS rotor-synchronous filtering. A detached, keyed, phase-rotating scatterer acts as the second interferometer element. Lock-in demodulation of ordinary C/N0 and carrier-phase outputs recovers per-satellite fringe phasors, which then drive per-PRN trust and journaled discipline.

The closest prior art moves the antenna ([US 9,958,549](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9958549); [rotating antenna](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10892223/)) or replaces it with a pattern-switching design ([ESPAR](https://www.researchgate.net/publication/3017964_Direction-of-Arrival_Estimation_Using_Radiation_Power_Pattern_With_an_ESPAR_Antenna)). Three searches found no modulated-scatterer GNSS spoofing detector. Three queries cannot exclude publication under other terminology.

## References & Prior Art Checks
Found by search:
- [US 9,958,549](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9958549), Psiaki et al., antenna-motion spoofing detection.
- [Single rotating antenna, Sensors 2024](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10892223/).
- [Taillefer, Hirata, Ohira, ESPAR DoA](https://www.researchgate.net/publication/3017964_Direction-of-Arrival_Estimation_Using_Radiation_Power_Pattern_With_an_ESPAR_Antenna).
- [C/N0 with variable antenna orientations](https://arxiv.org/pdf/2510.16229).
- [Psiaki and Humphreys, "GNSS Spoofing and Detection"](https://radionavlab.ae.utexas.edu/images/stories/files/papers/gnss_spoofing_detection.pdf).
- [US 11,573,330](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11573330), single-antenna power and C/N0 check.

From recall:
- McMilin et al., ION GNSS+ 2014.
- Akos, NAVIGATION 2012.
- Larson et al., GNSS interferometric reflectometry.
- Bolomey and Gardiol, modulated scatterer technique.

**Prior art searched:**
1. `GNSS spoofing detection modulated backscatter tag passive scatterer near antenna single receiver interferometric C/N0 carrier phase`. Used: US 9,958,549; PMC10892223; US 11,573,330; the Psiaki and Humphreys survey.
2. `single antenna GNSS spoofing detection switched parasitic element ESPAR OR "time-modulated" OR "reconfigurable intelligent surface" direction of arrival pattern diversity`. Used: Taillefer ESPAR paper; PMC10892223.
3. `"GNSS" OR "GPS" "backscatter" OR "reconfigurable intelligent surface" OR "modulated scatterer" OR "rotor blade modulation" spoofing detection satellite navigation signal reflected tag phase direction of arrival`. Used: arXiv 2510.16229. No backscatter, RIS or rotor-modulation hits.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/keyed-backscatter-fringe-tags-for-retrofit-gnss-spoofing-detection-and-timing-holdover)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-keyed-backscatter-fringe-tags-for-retrofit-gnss-spoofing-detection-and-timing-holdover)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-keyed-backscatter-fringe-tags-for-retrofit-gnss-spoofing-detection-and-timing-holdover)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Keyed-Backscatter-Fringe-Tags-for-Retrofit-GNSS-Spoofing-Detection-and-Timing-Holdover.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Keyed-Backscatter-Fringe-Tags-for-Retrofit-GNSS-Spoofing-Detection-and.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Keyed-Backscatter-Fringe-Tags-for-Retrofit-GNSS-Spoofing-Detection-a.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/dYGofW2X5aWBBlH_U94TiEKUurL8gzJO1U-SWY6VaPU)
- [View Implementation Guide on Arweave](https://arweave.net/d9uemV5VBDiv11axmRsOL_fCvJU2yQZdQSc17Bzpxzc)

**Suggested Citation:**
> Unpatentable.org (2026). *Keyed Backscatter Fringe Tags for Retrofit GNSS Spoofing Detection and Timing Holdover.* Defensive Publication Series.
> https://unpatentable.org/innovation/keyed-backscatter-fringe-tags-for-retrofit-gnss-spoofing-detection-and-timing-holdover

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "RF Technologies",
  "published": "2026-12-08",
  "arweave_main_tx": "dYGofW2X5aWBBlH_U94TiEKUurL8gzJO1U-SWY6VaPU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "d9uemV5VBDiv11axmRsOL_fCvJU2yQZdQSc17Bzpxzc",
  "value_unlocked": "$44.5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
