---
title: ""
type: landing

design:
  spacing: "5rem"

sections:
  - block: resume-biography-3
    content:
      username: admin
      button:
        text: Download CV
        url: /uploads/luca-malavolta-cv-en.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    id: research
    content:
      title: My Research
      text: |-
        I study how planets form and evolve by measuring their masses, orbits, and physical properties. I combine space-based photometry with ground-based spectroscopy and develop methods to distinguish planetary signals from stellar variability.

        **PLATO** (PLAnetary Transits and Oscillations of stars) is an ESA mission designed to find and study rocky planets around Sun-like stars, including planets in the habitable zone. Its Ground-based Observation Programme will use precision radial velocities to measure the masses of planets discovered in transit. ESA plans to launch PLATO in April 2027. I am a member of the PLATO Science Core Team, and I lead work on light-curve filtering, radial-velocity reprocessing and homogenisation, and spectroscopic data and catalogues.

        The **HARPS-N Collaboration** uses guaranteed observing time on the HARPS-N spectrograph at the Telescopio Nazionale Galileo on La Palma to discover and characterise exoplanets. We combine precision radial velocities with transit observations from missions such as Kepler, K2, and TESS to measure the masses and densities of small planets. I have been a member of the Science Team since 2012, chaired the collaboration from April 2023 to June 2025, and lead its science case on ultra-short-period planets.

        **GAPS** (Global Architecture of Planetary Systems) is an Italian collaboration investigating why planetary systems develop such different architectures. At the Telescopio Nazionale Galileo, it uses HARPS-N and, through GIARPS, the near-infrared spectrograph GIANO-B. I led the programme on planets in open clusters in the original GAPS project. In GAPS-2, my work has included coordinating observations with the HARPS-N guaranteed-time team, selecting targets for young systems, and connecting the survey with TESS.

        I develop **PyORBIT**, an open-source Python package for modelling light curves and radial-velocity data together, accounting for stellar activity when estimating planetary properties. [Explore the projects](/projects/).
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      archive:
        enable: true
        text: Full publication list
        link: https://research.unipd.it/cris/rp/rp01040
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: article-grid
      columns: 3
  - block: collection
    id: teaching
    content:
      title: Teaching
      sort_by: title
      sort_ascending: true
      filters:
        folders:
          - teaching
    design:
      css_class: teaching-courses
      view: article-grid
      columns: 3
  - block: markdown
    id: news
    content:
      title: News & Talks
      text: |-
        ### PyORBIT 12 beta
        The first beta of PyORBIT 12 (12.0.0b0), my open-source package for modelling exoplanet orbits and stellar activity, is available in the [development branch](https://github.com/LucaMalavolta/PyORBIT/tree/development).

        ### PLATO Exoplanet Science Programme · 16–18 September 2026
        I co-authored two contributions to the Warwick meeting, a talk on separating stellar variability from the planetary signals of CoRoT-7 and a poster introducing simulated PLATO light curves. [Conference abstracts](https://warwick.ac.uk/fac/sci/physics/research/astro/research/meetings/platoesp2026/abstracts/)

        ### Exoplanets 6 · 29 June–3 July 2026
        Our poster in Porto explored how to pin down the densities of ultra-hot super-Earths observed with JWST. [Poster programme](https://www.iastro.pt/research/conferences/exoplanets6/PosterListExo6.pdf#page=3)

        ### Francesco Lucchin PhD School · 28–29 May 2026
        I led hands-on sessions in Nicolosi on using Monte Carlo methods to model exoplanet observations. [School programme](https://indico.ict.inaf.it/event/3330/timetable/?view=standard_numbered)

        ### MORFEO and ANDES meeting · 13 May 2026
        In Naples, I presented how the ANDES spectrograph on the Extremely Large Telescope could help confirm transiting exomoon candidates found by PLATO. [Meeting programme](https://indico.ict.inaf.it/event/3450/timetable/?view=standard_numbered)

        ### Extremely Precise Radial Velocities 6 · 3 July 2025
        In Porto, I presented the work of the PLATO Stellar Variability Working Group and co-organised a session on using radial velocities to weigh Earth analogues. [Workshop programme](https://www.iastro.pt/research/conferences/eprv6/EPRV6-Programme.pdf#page=14)

        ### PLATO Exoplanet Science Programme · 24 June 2025
        In an invited talk in Marseille, I discussed how stellar variability affects the search for and characterisation of Earth analogues. [Conference programme](https://plato-esp2025.sciencesconf.org/resource/page/id/10)

        ### Exoplanets in Italy · 26 February 2025
        In Rome, I presented the HARPS-N Collaboration’s progress towards measuring the properties of Earth analogues. [Conference programme](https://indico.ict.inaf.it/event/3040/timetable/?view=standard_numbered)
    design:
      columns: '1'
---
