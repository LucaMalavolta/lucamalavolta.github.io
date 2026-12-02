---
title: ""
type: landing

design:
  spacing: "5rem"

sections:
  - block: resume-biography-3
    content:
      username: admin
      education:
        - area: Associate Professor
          year: 2023
          institution: University of Padua
        - area: PhD in Astronomy
          year: 2013
          institution: University of Padua
        - area: MSc in Astronomy
          year: 2009
          institution: University of Padua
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

        I develop **PyORBIT**, an open-source Python package for modelling astrometric, photometric, and spectroscopic data together, accounting for stellar activity when estimating planetary properties. [Explore the projects](/projects/).
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      count: 6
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
      view: teaching-grid
      columns: 3
  - block: news-list
    id: news
    content:
      title: News & Talks
      items:
        - title: PyORBIT 12 released
          date: 2 December 2026
          image: PyORBIT_logo_transp1.png
          image_page: /project/pyorbit
          image_alt: PyORBIT logo
          summary: >-
            PyORBIT 12 adds support for Gaia DR4 along-scan astrometry, joint photodynamical modelling of transits and radial velocities with TRADES, and updated Rossiter–McLaughlin models that account for stellar activity. The release requires Python 3.14 or newer. [PyPI](https://pypi.org/project/pyorbit-package/12.0.0/) · [Documentation](https://pyorbit.readthedocs.io/)
        - title: PLATO Exoplanet Science Programme
          date: 16–18 September 2026
          image: media/news/plato.webp
          image_alt: Poster for the 2026 PLATO Exoplanet Science Programme in Warwick
          summary: >-
            I co-authored two contributions to the Warwick meeting, a talk on separating stellar variability from the planetary signals of CoRoT-7 and a poster introducing simulated PLATO light curves. [Conference abstracts](https://warwick.ac.uk/fac/sci/physics/research/astro/research/meetings/platoesp2026/abstracts/)
        - title: Exoplanets 6
          date: 29 June–3 July 2026
          image: media/news/exoplanets-6.webp
          image_alt: Exoplanets 6 conference badge
          summary: >-
            Our poster in Porto explored how to pin down the densities of ultra-hot super-Earths observed with JWST. [Poster programme](https://www.iastro.pt/research/conferences/exoplanets6/PosterListExo6.pdf#page=3)
        - title: Francesco Lucchin PhD School
          date: 28–29 May 2026
          image: media/news/lucchin.webp
          image_alt: Poster for the spring 2026 Francesco Lucchin PhD School
          summary: >-
            I led hands-on sessions in Nicolosi on using Monte Carlo methods to model exoplanet observations. [School programme](https://indico.ict.inaf.it/event/3330/timetable/?view=standard_numbered)
        - title: MORFEO and ANDES meeting
          date: 13 May 2026
          image: media/news/andes.webp
          image_alt: Illustration of the Extremely Large Telescope from the meeting programme
          summary: >-
            In Naples, I presented how the ANDES spectrograph on the Extremely Large Telescope could help confirm transiting exomoon candidates found by PLATO. [Meeting programme](https://indico.ict.inaf.it/event/3450/timetable/?view=standard_numbered)
---
