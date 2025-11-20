# Getting Started

# clone the project
- git clone https://github.com/yourusername/payslip-system.git

- cd payslip-system


# create DB connection
- psql -U postgres

- CREATE DATABASE payslipdb;

- CREATE DATABASE payslipdb_test;


## Install dependencies
go mod tidy


## Run dev server
go run .


## Run Test
Run tests