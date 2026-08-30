# Conversational Commercial Vehicle Search

This project is a voice-first assistant for finding used commercial vehicles through natural conversation. It turns spoken requests into structured search constraints, retrieves matching catalog records, and produces grounded recommendations without inventing vehicle details.

The system is designed to support follow-up turns such as changing a budget, location, body type, or payload requirement while retaining the rest of the conversation context. It also covers zero-result handling, latency measurement, and an evaluation harness for testing search correctness and conversational behavior.

## Project Areas

- **Voice and conversation:** speech input, intent and constraint extraction, cross-turn memory, and spoken responses.
- **Catalog search:** hard filtering and ranking over structured commercial-vehicle listings.
- **Grounded recommendations:** responses are based only on catalog fields returned by search.
- **Synthetic catalog:** reproducible generation of realistic test listings, validation, Parquet/CSV output, and MotherDuck loading.

## Documentation

- [[Synthetic Catalog Generation|DATA_GEN_DETAIL]] — detailed generation architecture, taxonomy, distributions, pricing assumptions, validation, provenance, and storage design.

The repository also includes the assignment specification and a concise data-generation overview under `docs/`.
