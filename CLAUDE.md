# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a study materials repository for the **Securities Industry Essentials (SIE) exam**, a foundational financial industry certification exam. The repository contains no code - it's purely educational content organized for exam preparation.

## Repository Structure

### English Materials (Root Directory)
- `Securities Industry Essentials (SIE).md` (824KB) - Complete STC study manual converted to markdown
- `Steven M Rice - SIE Exam_ 1001 Practice Questions For Dummies For Dummies Business Personal Finance-For Dummies.md` (686KB) - 1001 practice questions
- Corresponding PDF versions of the above materials

### Chinese Study Materials (中文学习资料/)

A comprehensive Chinese-language study guide designed for learners with limited English proficiency and no financial background. Files are numbered for sequential learning:

1. **00-SIE考试知识框架总览.md** - Exam framework overview
   - Exam structure and content distribution
   - 4 modules breakdown with importance ratings
   - 20 chapters organized by topic

2. **01-基础金融概念中文讲解.md** - Basic financial concepts in Chinese
   - Fundamental securities market concepts
   - Product types (stocks, bonds, funds, ETFs, options)
   - Market participants and regulatory framework
   - Intended for Week 1, read 3 times

3. **02-核心英文术语对照表.md** - English-Chinese terminology glossary
   - 300 core exam terms with translations
   - Organized into 9 thematic sections
   - Importance rated with ⭐⭐⭐ / ⭐⭐ / ⭐ system

4. **03-SIE考试学习路线图.md** - 4-month study roadmap
   - Detailed weekly/daily study plans
   - 4 progressive phases (Foundation → Systematic Learning → Practice → Mock Exams → Final Review)
   - Study methods and time allocation guidance

5. **04-考试快速参考手册.md** - Quick reference handbook
   - Top 20 high-frequency exam topics
   - Key numbers and formulas
   - Frequently confused concepts side-by-side
   - Pre-exam review checklist

6. **README.md** - Complete usage guide
   - How to use each document
   - Learning path recommendations
   - Study technique suggestions
   - Progress tracking guidelines

## Content Philosophy

The Chinese materials follow a specific pedagogical approach:

1. **Chinese-first understanding** - Learn concepts in Chinese before memorizing English terminology
2. **Gradual complexity** - Start with framework overview, build foundation, then practice
3. **Importance-weighted** - Focus on Modules 2 (44%) and 3 (31%) which comprise 75% of exam
4. **Understanding over memorization** - Emphasize conceptual understanding with real-world examples

## SIE Exam Key Facts

- **Format**: 75 scored multiple-choice questions + 10 unscored experimental questions
- **Duration**: 1 hour 45 minutes (105 minutes)
- **Passing score**: 70% (at least 53 correct out of 75)
- **Content breakdown**:
  - Module 2: Products & Risks (33 questions, 44%) ⭐⭐⭐⭐⭐
  - Module 3: Trading, Accounts & Prohibited Activities (23 questions, 31%) ⭐⭐⭐⭐
  - Module 1: Capital Markets Knowledge (12 questions, 16%) ⭐⭐⭐
  - Module 4: Regulatory Framework (7 questions, 9%) ⭐⭐

## When Working with This Repository

### This is NOT a code repository
- No build commands, linters, test runners, or CI/CD
- No dependencies to install or environments to configure
- Focus is on content organization and study material quality

### Common Tasks

**Viewing/Analyzing Content**
```bash
# View Chinese study materials
ls -lh 中文学习资料/

# Search for specific terms across materials
grep -r "term" . --include="*.md"

# Count study material sizes
du -sh *.md *.pdf
```

**Content Quality Tasks**
When asked to help with study materials:
- Extract and summarize key concepts from English materials
- Translate financial terminology accurately (English ↔ Chinese)
- Create practice questions or study aids
- Identify inconsistencies between Chinese and English materials
- Format or reorganize content for better readability

**Terminology Standards**
When working with financial terms, maintain consistency:
- Use official FINRA/SEC terminology for English
- Follow the terminology mappings in `02-核心英文术语对照表.md` for Chinese translations
- Mark importance levels: ⭐⭐⭐ (must-know) / ⭐⭐ (important) / ⭐ (good-to-know)

### File Organization Principles

1. **Numbered files** in 中文学习资料/ indicate learning sequence (00 → 04)
2. **Chinese filenames** are intentional for native speaker accessibility
3. **Large markdown files** in root are reference materials, not meant for sequential reading
4. **README-first** approach - always check 中文学习资料/README.md for usage context

## Study Material Maintenance

When updating or improving study materials:

1. **Maintain bilingual consistency** - Changes to concepts should be reflected in both English source materials and Chinese explanations
2. **Preserve learning sequence** - The numbered files (00-04) form a pedagogical progression
3. **Respect importance ratings** - The ⭐ system helps learners prioritize; changes should maintain this guidance
4. **Keep exam-focused** - All content should directly support SIE exam preparation, not general financial education

## Reference Resources

The materials reference these authoritative sources:
- **FINRA** - Financial Industry Regulatory Authority (primary exam administrator)
- **SEC** - Securities and Exchange Commission (regulatory framework)
- **STC** - Securities Training Corporation (official study manual provider)
- **Steven M. Rice** - "SIE Exam For Dummies" author (practice questions source)
