---
title: 'Experience'
date: 2023-10-24
type: landing

design:
  spacing: '2rem'

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: resume-experience
    content:
      username: me
      # Education or Experience section first?
      is_education_first: true
    design:
      # Hugo date format
      date_format: 'January 2006'
      # Compatibility fallback for versions that read this flag in design
      is_education_first: true
  - block: resume-awards
    content:
      title: Awards
      username: me
    design:
      spacing:
        padding: [0, 0, 0, 0]
---
