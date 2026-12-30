Cybersecurity Password Manager

About the Project

The Cybersecurity Password Manager is a standalone, console-driven Java application engineered to protect sensitive authentication secrets through Object-Oriented Programming (OOP) and native cryptography. Using Java's Cryptography Architecture (javax.crypto and java.security) without third-party libraries, it combines SHA-256 key derivation with 128-bit AES encryption, enforces Master Password authentication with a three-attempt brute-force lockout, and persists data in a serialized binary vault (vault.dat).

Objectives

Eliminate plaintext credential storage in files, spreadsheets, or browser caches.

Mitigate account takeovers, credential stuffing, and password reuse risks.

Enforce strong symmetric encryption and brute-force-resistant vault access.

Decouple cryptographic operations from domain logic via modular OOP design.

Provide automated password generation, entropy analysis, and security auditing.

Main Modules

Master Password Authentication & Lockout

Vault & Credential Management

Cryptographic Service (CryptoService)

Credential Domain Models (WebCredential, BankCredential, WifiCredential)

Password Generator (SecureRandom CSPRNG)

Strength & Entropy Analyzer

Automated Security Audit (Weak & Reused Passwords)

Binary Vault Persistence (vault.dat)

Technology Stack

Language: Java

Cryptography: Java Cryptography Architecture (javax.crypto, java.security — AES-128, SHA-256, SecureRandom)

Storage: Java Object Serialization (vault.dat)

Architecture Style: Console-driven OOP Application

System Architecture

The application is organized into modular logical layers:

Presentation Layer: Console CLI & Vault Traversal

Application / Domain Layer: Credential Hierarchy, CryptoService, Generator, Entropy Analyzer, Audit Engine

Persistence Layer: Serialized Binary Vault (vault.dat)

Project Documentation

This repository includes:

Project Report

Project Presentation

Use Case Diagram

Class Diagram

Sequence Diagram

Activity Diagram

ER / Domain Model Diagram
