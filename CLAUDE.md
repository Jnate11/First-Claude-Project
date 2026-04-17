# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is a single-file web project. Currently contains one game:

- **tictactoe.html** — Self-contained 2-player Tic Tac Toe (HTML + CSS + JS, no dependencies)

## Running

Open any `.html` file directly in a browser — no build step, no server required.

## Version Control

Commit and push to GitHub regularly throughout any work session — after each meaningful change, not just at the end. Use clean, descriptive commit messages. This ensures work is never lost and progress is always recoverable from the remote.

## Architecture

Each game/app is a standalone `.html` file with inline `<style>` and `<script>` tags. There are no external dependencies, bundlers, or frameworks. New projects should follow the same pattern: one self-contained file per app.
