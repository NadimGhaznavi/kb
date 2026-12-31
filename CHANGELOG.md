# Changelog

All changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Summary

Operators can find running pods by node or namespace, watch pod changes and distinguish tunnel, Service and DNS failures during K3s maintenance. The knowledge base now uses the Bear & Moose theme. The homepage links directly to common guides and groups the full collection by topic.

### Fixed

- Point the homepage K3s button to the same cheatsheet as the topic list so it follows the generated permalink.

### Changed

- Rename the sidebar link from “My Website” to “Bear & Moose” and keep its destination unchanged.
- Expand the K3s cheatsheet with pod filters, node sorting and live updates. Explain how to check container readiness.
- Check fixed Flannel peers and VIP ownership, document the split listener and run direct HTTP probes before DNS in the worker guide.

- Use the KB logo in the masthead and favicon and keep the author profile below articles on small screens.
- Add English page metadata, fix the K3s cheatsheet and image links, and configure the GitHub Pages workflow for main.

## K3s Work

- Audit DNS for all machines for the IPv4 and IPv6 lab.osoyalce.com zones.

