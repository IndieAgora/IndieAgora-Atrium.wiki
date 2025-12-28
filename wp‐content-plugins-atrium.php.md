# IA Atrium (Core Shell)

IA Atrium is the core shell plugin for the Atrium platform. It provides the foundational runtime that other Atrium plugins project into (e.g. Connect, Discuss, Stream). The design goal is to keep the shell stable and minimal, while features are implemented as separate micro-plugins.

This repository contains the bootstrap entry file (`ia-atrium.php`) which registers the plugin with WordPress, defines shared constants, loads the core classes, and instantiates the main shell class during WordPress boot.

## What this plugin is responsible for
- Providing a stable “Atrium shell” foundation that other plugins can extend.
- Defining canonical plugin constants (version/path/url) for internal includes and assets.
- Loading the core implementation classes from `/includes`.
- Booting the shell at the correct point in the WordPress lifecycle (`plugins_loaded`).

## What this plugin is not responsible for
- Implementing feature logic for Connect / Discuss / Stream directly.
- Owning business rules for identity, forum integration, video integration, etc.
  Those belong in dedicated micro-plugins that hook into the Atrium shell.

## Entry point
- `wp-content/plugins/ia-atrium/ia-atrium.php`

## Core implementation
- `includes/class-ia-atrium.php`
- `includes/class-ia-atrium-assets.php`
