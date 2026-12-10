# Manual Software Release Management

## Overview

This project demonstrates the fundamental stages of software delivery using a small static application and macOS command-line tools.

## Problem Statement

Manual software releases can introduce errors. Teams need a repeatable process for building, testing, deploying and recovering applications.

## Delivery Workflow

Source Code → Build → Test → Deployment → Validation → Rollback

## Technologies Used

- macOS ARM64
- Shell commands
- HTML
- Git and GitHub

## How to Reproduce the Lab

1. Create a working application in the `src` directory.
2. Copy the source file into the `build` directory.
3. Validate the expected application content using grep.
4. Copy the validated build into the `production` directory.
5. Save a backup of the working version.
6. Simulate a failed release.
7. Restore the previous working version.

## Results

- Successfully simulated an initial software deployment.
- Identified a failed content validation test.
- Practised recovering the previous working version.

## Limitations

This is a local file-based learning project. It does not use a real web server, cloud infrastructure or an automated CI/CD system.

## Learning Outcomes

Software delivery lifecycle, basic command-line operations, release validation and rollback fundamentals.p