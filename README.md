# Utilities & Tools

## Overview
Collection of specialized utility scripts and tools for various practical applications including data conversion, inventory management, and decision support systems.

## Projects

### 1. Seismology Data Converter
**File**: `Seismology-Data-Converter.ipynb`

Specialized data format converter for earthquake and seismology research.

**Purpose**: Convert seismology data between different formats for hypocenter analysis

**Technologies**:
- Python
- Pandas
- Custom data parsing
- File I/O operations

**Conversion Pipeline**:
- **Input**: TXT format (raw seismology data)
- **Processing**: CSV format (intermediate, structured data)
- **Output**: PHA format (Phase data for hypocenter determination)

**Features**:
- Automated format detection
- Data validation
- Error handling
- Batch processing capability

**Use Case**:
- Earthquake research
- Seismic data analysis
- Hypocenter location determination
- Geophysical studies

**Domain**: Geophysics/Seismology

---

### 2. Inventory Management System
**File**: `Inventory-Management.ipynb`

Simple console-based inventory tracking system for small businesses.

**Technologies**:
- Python
- Object-Oriented Programming
- Data structures (dictionaries, lists)
- File persistence

**Features**:

#### Core Functionality
- Add new items
- Update existing items
- Delete items
- View inventory
- Search functionality
- Stock level tracking

#### Data Management
- Item name and description
- Quantity tracking
- Price management
- Category organization
- Low stock alerts (potential)

#### User Interface
- Console-based menu system
- User-friendly prompts
- Input validation
- Error handling

**Applications**:
- Small retail shops
- Warehouse management
- Personal inventory tracking
- Educational project for OOP

**Highlights**: Clean code structure, easy to extend

---

### 3. Restaurant Recommendation System (Fuzzy Logic)
**File**: `Restaurant-Fuzzy-Logic.ipynb`

Intelligent decision support system using fuzzy logic for restaurant recommendations.

**Technologies**:
- Python
- Fuzzy Logic
- scikit-fuzzy (or custom implementation)
- Decision support systems

**Input Variables**:
1. **Service Quality**
   - Poor
   - Average
   - Good
   - Excellent

2. **Food Taste**
   - Bad
   - Acceptable
   - Delicious
   - Outstanding

**Output**:
- **Recommendation Score** (0-100)
- **Recommendation Level** (Not Recommended → Highly Recommended)

**Fuzzy Logic Components**:

#### Fuzzification
- Convert crisp inputs to fuzzy sets
- Membership functions for each variable
- Linguistic variables definition

#### Inference Engine
- Fuzzy rules (IF-THEN statements)
- Rule evaluation
- Fuzzy reasoning

#### Defuzzification
- Convert fuzzy output to crisp value
- Centroid method (or similar)
- Final recommendation score

**Example Rules**:
- IF service is excellent AND food is delicious THEN highly recommended
- IF service is poor OR food is bad THEN not recommended
- IF service is good AND food is acceptable THEN moderately recommended

**Applications**:
- Restaurant review platforms
- Tourism apps
- Food delivery services
- Decision support for dining choices

**Advantages**:
- Handles uncertainty
- Human-like reasoning
- Flexible rule system
- No training data required

---

## Technical Skills Demonstrated

### Data Processing
- Format conversion
- Data validation
- Error handling
- File I/O operations

### Software Development
- Object-Oriented Programming
- User interface design
- Code organization
- Modular architecture

### Artificial Intelligence
- Fuzzy logic systems
- Decision support
- Rule-based reasoning
- Intelligent systems

### Problem Solving
- Domain-specific solutions
- Practical applications
- User-centric design
- Efficiency optimization

## Domain Applications

### Scientific Computing
- Seismology data processing
- Research data management
- Format standardization

### Business Management
- Inventory control
- Stock tracking
- Business operations

### Decision Support
- Recommendation systems
- Fuzzy reasoning
- Intelligent assistants

## Tools & Libraries

**Core Python**:
- Pandas (data manipulation)
- NumPy (numerical operations)
- OS/sys (file operations)

**Specialized**:
- scikit-fuzzy (fuzzy logic)
- Custom parsers
- File format handlers

**Development**:
- Jupyter Notebooks
- OOP design patterns
- Error handling

## Use Cases by Sector

### Research & Academia
- Data conversion for analysis
- Standardized formats
- Reproducible research

### Small Business
- Inventory management
- Stock control
- Cost tracking

### Hospitality & Food
- Restaurant recommendations
- Quality assessment
- Customer decision support

## Skills Highlighted

### Technical
- Data format expertise
- Algorithm implementation
- System design
- Code quality

### Practical
- Real-world problem solving
- User experience focus
- Domain knowledge application
- Tool development

### AI/Logic
- Fuzzy logic implementation
- Rule-based systems
- Intelligent decision making
- Uncertainty handling

## Future Enhancements

### Seismology Converter
- GUI interface
- Additional format support
- Batch processing optimization
- Visualization tools

### Inventory System
- Database integration
- Web-based interface
- Barcode scanning
- Sales tracking
- Analytics dashboard

### Restaurant Recommender
- Machine learning integration
- User preference learning
- Web scraping for reviews
- Location-based recommendations
- Mobile app integration

## Note

These utility projects demonstrate the ability to create practical, domain-specific tools that solve real-world problems. Each project shows attention to user needs, code quality, and practical applicability across different sectors.
