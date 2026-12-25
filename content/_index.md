---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: sm # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: 'Research'
      subtitle: ''
      text: |-
        I work on TeV gamma-ray astronomy with the HAWC Observatory. My PhD research measured the extended TeV halos around the Geminga and Monogem pulsars. I also study individual gamma-ray sources through multiwavelength analyses, such as HESS J1857+026 with Fermi-LAT, VERITAS and HAWC data, and use HAWC observations of the blazar Mrk 421 to constrain the extragalactic background light.

        Other work includes searching the HAWC sky for flaring and transient emission, and simulations for the proposed SWGO observatory.
    design:
      columns: '1'
  - block: collection
    id: projects
    content:
      title: Software
      text: ''
      filters:
        folders:
          - projects
    design:
      view: card
  - block: collection
    id: papers
    content:
      title: Publications
      text: ''
      filters:
        folders:
          - publications
    design:
      view: citation
---
