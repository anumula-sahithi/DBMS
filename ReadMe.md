# Indian Premier League (IPL) Relational Database Project

A comprehensive relational database project modeled on the Indian Premier League (IPL), developed to demonstrate advanced ER modeling, relational schema design, and normalization practices.

---

## Description

This project implements a normalized relational database system for the IPL. Starting from an ER diagram, a systematic ER-to-Relational conversion methodology was applied, covering all major relationship types and normalization forms (1NF, 2NF, and 3NF). The design includes complex entity mapping scenarios such as weak entities, multivalued attributes, and n-ary relationships.

---

## Key Features

### ER to Relational Model Mapping
- **Regular Entities**:  
  `Broadcasters`, `Season`, `Match`, `Team`, `Sponsors`, `Venue`, `Umpire`, `Player`

- **Weak Entities**:  
  `Toss`, `Staff`, `Batsman Stats`, `Bowler Stats`

- **Binary Relationships**:  
  Implemented using the foreign key approach

- **N-ary Relationships**:  
  Modeled as separate relations (e.g., `Brought To You By`, `Hosted At`)

- **Multivalued Attributes**:  
  Extracted into separate relations (e.g., `Titles`)

---

## Normalization

- Converted to **First Normal Form (1NF)** by eliminating multivalued attributes  
- Verified **Second Normal Form (2NF)** by ensuring full functional dependency on primary keys  
- Verified **Third Normal Form (3NF)** by removing transitive dependencies  

---

## Special Attribute Handling

- Composite primary keys used where required  
- Foreign keys included for accurate relationship mapping  
- Attributes such as `Bid Amount` incorporated into relevant relations  

---

## Concepts Demonstrated

- ER to Relational mapping techniques  
- Handling strong and weak entity sets  
- Conversion of 1:1, 1:N, and N-ary relationships  
- Multivalued attribute decomposition  
- Normalization up to 3NF  
- Schema refinement and dependency management  

---

## Entity Highlights

- **Match**: Central entity connected to `Toss`, `Venue`, `Teams`, and `Umpires`  
- **Player**: Linked with `Team` and appears in both batting and bowling statistics  
- **Brought To You By**: N-ary relationship between `Broadcasters`, `Sponsors`, and `Players`  
- **Hosted At**: Many-to-many relationship between `Match` and `Venue`  

---

## Deliverables

- ER Diagram  
- Step-by-step relational model conversion  
- Final normalized relational schema (3NF)  
- Detailed justification for all design decisions  

---

## Final Notes

This project demonstrates end-to-end relational database design, from conceptual ER modeling to fully normalized relational schemas. All conversion steps strictly follow standard database design principles and are thoroughly justified.
