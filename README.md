# Gym Management System
ASP.NET Core MVC app for running a gym: members, memberships, plans, trainers, sessions and bookings.
Demo: [HTTPS link when available]

## Stack
ASP.NET Core MVC, EF Core, SQL Server, ASP.NET Identity

## Features
- Login with role-based access (SuperAdmin, Admin)
- Manage members, plans, memberships, trainers, sessions and bookings
- Health records per member
- Seeded roles, admin user and sample data on first run

## Structure
- GymSystem.PL: MVC, controllers, views
- GymSystem.BLL: services, view models
- GymSystem.DAL: EF Core, repositories, migrations, seeding

## Run
1. Set ConnectionStrings:DefaultConnection in GymSystem.PL/appsettings.json
2. dotnet ef database update
3. dotnet run --project GymSystem.PL
