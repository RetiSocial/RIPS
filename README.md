# Reti Social

Reti Social is a privacy-first social application built on Reticulum and LXMF.

- **Transport**: Reticulum
- **Messaging format**: LXMF (for DM interoperability)
- **Feed model**: strict follow-only delivery by default (no public propagation unless explicitly enabled by a future RIP)
- **Goal**: a small, interoperable set of “RIP” specifications (Nostr-like) so multiple apps can implement compatible behavior.

## Core principles

- **Use Reticulum defaults**
  - No custom encryption suites required for interoperability.
  - Rely on Reticulum’s end-to-end encryption and LXMF’s authenticated message structure.
- **Interoperability first**
  - DMs MUST remain readable and deliverable by existing LXMF clients (eg. MeshChat / Sideband).
  - Extensions live in LXMF `Fields` and must be optional.
- **Strict follow-only feed visibility**
  - A user only receives feed events from identities they follow *and* that have approved the follow (configurable by the followee).
  - Default delivery is direct to approved followers, not global broadcast.

## Documentation

- `docs/ARCHITECTURE.md` - System design and message handling
- `docs/DESTINATIONS.md` - Reticulum destination naming and roles
- `docs/FIELDS_REGISTRY.md` - LXMF Fields dictionary reference
- `docs/INTEROPERABILITY.md` - Compatibility with existing LXMF clients
- `docs/ROADMAP.md` - Implementation phases

## Reti Improvement Proposals (RIPs)

- `docs/rips/RIP-0001.md` - Capability Discovery & Versioning
- `docs/rips/RIP-0002.md` - Profile Document
- `docs/rips/RIP-0003.md` - Direct Messages (LXMF Interop)
- `docs/rips/RIP-0004.md` - Follow Protocol
- `docs/rips/RIP-0005.md` - Feed Events (Posts & Replies)
- `docs/rips/RIP-0006.md` - Group Messaging
- `docs/rips/RIP-0007.md` - Blog Posts
- `docs/rips/RIP-0008.md` - Delivery Receipts
- `docs/rips/RIP-0009.md` - Propagation Node Support

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd Reti

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Or install as package
pip install -e .
```

## Running

```bash
# From repository root
python run.py

# Or if installed as package
reti-social
```

## Status

SDK and desktop application implemented. See `docs/ROADMAP.md` for details.
