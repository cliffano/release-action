# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 2.3.0 - 2026-12-11
### Added
- Add release_branch input to cut off the release on a separate branch
- Add create_pull_request input to create a pull request from the release branch
- Add release with branch and create pull request examples
- Add README Configuration section with input parameters

### Changed
- Rename example workflow to release-action-push-to-main-workflow.yaml
- Upgrade Actobat to 1.7.0

## 2.2.0 - 2026-11-02
### Changed
- Upgrade RTK to 4.4.0

## 2.1.0 - 2026-10-17
### Changed
- Replace Copilot Instructions with AGENTS.md
- Upgrade Actobat to 1.4.0
- Upgrade RTK to 4.3.0

## 2.0.0 - 2026-07-19
### Added
- Add example and test workflows
- Add Copilot instructions
- Add post-update-dotfiles run hook to ensure release workflows are using release-action latest main

### Changed
- Start using Actobat as Makefile
- Shift version setting to action.yml as custom property
- Upgrade actions/checkout to v7
- Upgrade actions/setup-node to v7
- Upgrade ad-m/github-push-action to v1.3.0
- Upgrade node to 26

## 1.4.0 - 2026-03-14
### Changed
- Switch default email to pakkunbot's noreply email

## 1.3.0 - 2025-11-28
### Changed
- Upgrade RTK to 4.2.0

## 1.2.0 - 2025-11-04
### Changed
- Upgrade RTK to 4.1.0
- Upgrade node version to 24

## 1.1.0 - 2025-01-19
### Added
- Add git_user_name and git_user_email input parameters
- Add checkout safe directory

### Changed
- Rename studio-release-action to release-action
- Upgrade node version to 22
- Pin workflows ubuntu to 24.04
- Pin RTK to 3.1.1

## 1.0.0 - 2024-05-22
### Changed
- Replace Makefile with direct rtk call to support cross-platform repos

## 0.10.0 - 2024-05-21
### Added
- Initial version
