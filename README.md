# 2
name: CI/CD Pipeline

on:
  push:
    branches:
      - master

jobs:
  build-test-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: docker --version

      - run: docker build -t myapp .

      - run: docker run myapp

      - run: docker run myapp
