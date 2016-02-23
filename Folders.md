# Folder Structure

The root structure of a Vapor project should have the following files and folders.

- App
	- Controllers
	- Middleware
	- main.swift
- Packages
- Public
- Resources
- Package.swift

## Public

All files put in the `Public` folder at the root of your project will be available at the root of your domain. This is a great place to put your assets (`.css`, `.js`, `.png`, etc).

## Resources

All of your `View` files such as `.html` or `.stencil` should go here.