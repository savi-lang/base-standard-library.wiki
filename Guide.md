So you want to create a library for the Savi language, and you want the GitHub repository for it to always have the latest CI automation affordances that the standard library repositories have?

You've come to the right place!

# Overview

This wiki page will walk you through the steps of creating a new GitHub repository that uses this repository as an git upstream, allowing any changes to the CI automation held in this repository to trigger an automatic pull request into your own repository that you can approve and merge at your leisure.

Note that you're free to make changes to the files in your own repository, and any conflicts in the incoming changes will need to be settled by git automatically or by you manually in the usual way. Some changes are expected/required (like setting up your own `README.md` and `LICENSE.md`), but overall this repository is structured in such a way as to keep the need for manual intervention to a minimum, so as to avoid merge conflicts in the normal case.

Part of that is the reason why you're reading this guide in a GitHub Wiki page rather than in the `README.md` in the repo - so that this guide can be updated over time without causing continuous merge conflicts with the differing `README.md` text in all of the downstream repos.

# Repository Creation

To create a new repository using this repository as its base:
- click the **"+"** icon in the upper-right corner of the GitHub UI
- in the drop-down menu, select **"Import Repository"**
- in the **"old repository"** text field, paste `https://github.com/savi-lang/base-standard-library`
- configure the name, owner, and public/private setting as desired in the **"new repository details"** section

Note that you likely do **NOT** want to use the GitHub **"Fork"** button to "fork" this repository, because forked repositories are crippled in GitHub, being considered to be largely identical to their upstream rather than being treated as independent projects that share a bit of common git history with their upstream, as is the case with the intended usage of this repository.

Note also that this setup process does **NOT** use a GitHub "template repository", because that mechanism is intended for a one-time copy of files, rather than an ongoing upstream relationship that can pull in new changes over time.

# File Changes

The next step is to clone your new repository locally, so you can make a few file changes in git and commit them.

## Change `LICENSE.md`

The initial `LICENSE.md` is a standard BSD 3-Clause license that marks **Joe Eli McIlvain** as the copyright holder, since he is the creator and maintainer of most of the standard library repositories, which all use this repository as a base.

You'll want to mark yourself as the copyright holder, and possibly switch to a different license text if you like.

## Change `README.md`

The initial `README.md` is a short description of this repository and a link to this guide.

You'll want to change it to reflect the name and description of your own project.

# Secrets Setup

TODO: Include instructions for adding secrets used by GitHub Actions.