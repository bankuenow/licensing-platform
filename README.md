# Meridian Rights Engine

**Advanced Blockchain-Based Intellectual Property Licensing Platform**

Meridian Rights Engine is a revolutionary decentralized platform that transforms how creators, organizations, and licensees manage digital rights. Built on the Stacks blockchain, it provides comprehensive licensing orchestration with automated royalty distribution, usage tracking, and transparent revenue sharing through cryptographically secured intellectual property governance.

## Core Features

### Intelligent Asset Registration
- **Comprehensive IP Catalog**: Support for digital art, music, video, software, literary works, and patents
- **Ownership Verification**: Multi-layer authentication and validation systems
- **Content Integrity**: Cryptographic hash verification for asset authenticity
- **Geographic Availability**: Configurable regional licensing restrictions
- **Derivative Rights**: Granular permissions for derivative works and adaptations

### Dynamic Licensing Orchestration
- **Flexible License Types**: Commercial, educational, research, and derivative licensing
- **Temporal Controls**: Configurable license duration with automatic expiration
- **Geographic Restrictions**: Region-specific licensing with enforcement mechanisms
- **Usage Limitations**: Quantifiable usage tracking and compliance monitoring
- **Exclusive vs Non-Exclusive**: Granular control over licensing exclusivity
- **Sub-licensing Management**: Hierarchical licensing with revenue sharing

### Automated Revenue Distribution
- **Multi-Party Royalties**: Support for up to 10 revenue beneficiaries per asset
- **Configurable Splits**: Flexible percentage-based revenue distribution
- **Real-Time Settlements**: Automated royalty payments with transparent tracking
- **Escrow Management**: Secure holding and distribution of licensing fees
- **Cross-Platform Attribution**: Revenue tracking across multiple platforms

### Comprehensive Usage Analytics
- **Real-Time Tracking**: Live monitoring of asset utilization across platforms
- **Compliance Verification**: Automated checking against license terms
- **Geographic Analytics**: Location-based usage insights and restrictions
- **Revenue Attribution**: Direct correlation between usage and revenue generation
- **Audit Trail**: Immutable record of all licensing activities

### Sub-Licensing Ecosystem
- **Hierarchical Licensing**: Multi-tier licensing relationships with revenue cascading
- **Automated Approvals**: Smart contract-based sublicense validation
- **Revenue Cascading**: Automatic distribution through licensing hierarchies
- **Compliance Inheritance**: Sub-licenses automatically inherit parent restrictions

## Architecture

### Smart Contract Components

1. **Asset Registry** - Comprehensive intellectual property catalog with ownership verification
2. **Licensing Orchestration** - Dynamic license creation and management system
3. **Revenue Distribution** - Automated multi-party royalty distribution engine
4. **Usage Analytics** - Real-time tracking and compliance monitoring system
5. **Rights Holder Registry** - Creator authentication and reputation management
6. **Sub-Licensing Tracker** - Hierarchical licensing relationship management

### Asset Classifications

- **Digital Artwork** - NFTs, digital paintings, graphic designs
- **Musical Compositions** - Songs, instrumentals, sound recordings
- **Video Content** - Films, documentaries, educational videos
- **Software Code** - Applications, libraries, algorithms
- **Literary Works** - Books, articles, research papers
- **Patent Inventions** - Technical innovations and processes

### License Types

- **Commercial Standard** - General commercial usage rights
- **Commercial Exclusive** - Exclusive commercial licensing agreements
- **Non-Commercial** - Educational and personal use licensing
- **Educational** - Academic and institutional licensing
- **Research** - Scientific and academic research permissions
- **Derivative Works** - Rights to create adaptations and modifications

## Getting Started

### Prerequisites

- Stacks CLI installed
- Clarinet development environment
- Node.js 18+ (for testing utilities)
- Sufficient STX for deployment and transactions

### Installation

```bash
# Clone the repository
git clone repo
cd repo

# Install dependencies
npm install

# Run comprehensive tests
clarinet test

# Deploy to testnet
clarinet deploy --testnet
```

### Quick Start Guide

#### 1. Register Intellectual Asset

```clarity
(contract-call? .meridian-rights-engine register-intellectual-asset
  "Revolutionary AI Algorithm"
  "software-code"
  0x1234567890abcdef1234567890abcdef12345678
  "https://metadata.example.com/asset/1"
  true   ;; derivative permissions
  true   ;; commercial permissions
  (list "US" "CA" "EU")  ;; geographic availability
)
```

#### 2. Create Licensing Agreement

```clarity
(contract-call? .meridian-rights-engine create-licensing-agreement
  u1     ;; asset ID
  'SP1LICENSEE123456789
  "commercial-standard"
  (list "web-application" "mobile-app")
  (list "US" "CA")
  u525600  ;; 1 year duration
  u1000    ;; 10% royalty
  u1000000 ;; usage limitations
  false    ;; non-exclusive
)
```

#### 3. Configure Revenue Distribution

```clarity
(contract-call? .meridian-rights-engine configure-revenue-distribution
  u1  ;; asset ID
  (list 'SP1CREATOR123 'SP2COLLABORATOR456)
  (list u7000 u3000)  ;; 70% / 30% split
  u144  ;; daily distribution
)
```

#### 4. Report Usage Activity

```clarity
(contract-call? .meridian-rights-engine report-usage-activity
  u1     ;; license ID
  "web-display"
  u100   ;; usage quantity
  "US"   ;; geographic location
  "MyPlatform v2.1"
  0xabcdef1234567890abcdef1234567890abcdef12
)
```

#### 5. Create Sub-License

```clarity
(contract-call? .meridian-rights-engine create-sublicense-agreement
  u1     ;; parent license ID
  'SP3SUBLICENSEE789
  "Sub-license for mobile application deployment"
  u5000  ;; 50% revenue share
  u262800 ;; 6 month duration
)
```

## Security Features

### Multi-Layer Verification
- **Ownership Authentication**: Cryptographic proof of asset ownership
- **Content Integrity**: SHA-256 hash verification for all assets
- **License Validity**: Real-time validation of licensing agreements
- **Usage Compliance**: Automated monitoring against license terms

### Rights Protection
- **Geographic Enforcement**: Location-based access controls
- **Temporal Restrictions**: Time-bound licensing with automatic expiration
- **Usage Limitations**: Quantifiable usage tracking and enforcement
- **Derivative Controls**: Granular permissions for asset modifications

### Revenue Security
- **Escrow Management**: Secure holding of licensing payments
- **Automated Distribution**: Trustless royalty distribution system
- **Audit Transparency**: Immutable financial transaction records
- **Multi-Signature Support**: Enhanced security for high-value transactions

## Analytics & Reporting

### Usage Metrics
- Real-time asset utilization tracking
- Geographic usage distribution analysis
- Platform-specific performance metrics
- Compliance violation reporting

### Revenue Analytics
- Comprehensive revenue attribution tracking
- Multi-party distribution analysis
- Historical performance reporting
- Predictive revenue modeling

### License Management
- Active license portfolio overview
- Expiration date management
- Renewal opportunity identification
- Sub-licensing hierarchy visualization
