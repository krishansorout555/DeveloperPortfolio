# API Summary

## What is a REST API?

A REST API allows different applications to communicate with each other over the internet. It uses HTTP methods to request and exchange data.

## HTTP Status Codes

- 200: The request was successful.
- 404: The requested resource was not found.

## jq Filter

Command used:

cat API/github_profile.json | jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'

- name: Displays the GitHub user's name.
- repos: Displays the number of public repositories.
- followers: Displays the number of followers.
- joined: Displays the account creation date.
