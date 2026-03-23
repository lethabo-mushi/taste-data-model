# Taste Recommendation Data Model 🍹

## Overview
This data model represents how a personalised drink recommendation system can store and manage data.

## Entities

### User
- user_id
- name
- age

### Drink
- drink_id
- name
- type
- flavor
- sweetness
- alcohol

### Preference
- preference_id
- user_id
- flavor
- sweetness
- alcohol

### Order History
- order_id
- user_id
- drink_id
- date

## Relationships
- A user can have many preferences
- A user can order many drinks
- Drinks are linked to user behavior

## Purpose
This model supports recommendation systems by connecting user preferences with drink attributes.
