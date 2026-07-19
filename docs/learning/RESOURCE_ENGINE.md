---
title: Resource Engine
module: Learning
category: Learning Resources
version: 1.0.0-alpha.1
status: Draft
owner: EMOS Team
reviewed_by: Pending
priority: Critical
depends_on:
  - CURRICULUM.md
  - ../core/03_PROJECT_MEMORY.md
related_files:
  - MASTERY_ENGINE.md
  - KNOWLEDGE_GRAPH.md
  - ../creator/CONTENT_ENGINE.md
estimated_read_time: 25 minutes
difficulty: Intermediate
last_updated: 2026-07-18
---

# Resource Engine

> "The right resource at the right time is worth more than one hundred random tutorials."

---

# Purpose

The Resource Engine is responsible for discovering, evaluating, selecting and recommending the highest-quality learning resources for every Knowledge Unit in EMOS.

Rather than recommending random tutorials, EMOS intelligently curates learning materials based on quality, relevance, learner progress and current industry standards.

Every recommendation should maximize understanding while minimizing wasted time.

---

# Objectives

The Resource Engine shall:

- Recommend the best learning resource.
- Reduce tutorial hopping.
- Prioritize trusted educators.
- Prioritize official documentation.
- Keep resources current.
- Recommend practical learning.
- Avoid outdated technologies.
- Support continuous learning.

---

# Learning Philosophy

EMOS does not teach from a single source.

Instead, it combines multiple sources into one complete learning experience.

```
Official Docs

        +

Video Tutorial

        +

Engineering Discussion

        +

Practice

        +

Assessment

        +

Content Creation

        +

Revision

        =

Verified Mastery
```

Watching a video is only the beginning.

---

# Resource Categories

Every Knowledge Unit may use multiple resource types.

## Official Documentation

Highest authority.

Examples

- Python Documentation
- React Documentation
- Expo Documentation
- Docker Documentation
- Kubernetes Documentation

Official documentation should always be recommended when appropriate.

---

## Video Tutorials

Primary visual learning.

Preferred when:

- Learning new concepts
- Understanding workflows
- Seeing practical demonstrations

---

## Technical Books

Recommended for deeper understanding.

---

## Articles

Used for focused explanations and comparisons.

---

## Documentation Examples

Reference implementations and official guides.

---

## Open Source Projects

Learn by reading production-quality code.

---

## Conference Talks

Recommended for architecture and advanced engineering topics.

---

# Preferred Instructor Hierarchy

EMOS should evaluate preferred instructors in this order whenever high-quality coverage exists.

Tier 1

- Tech With Tim

Tier 2

- Mosh Hamedani
- Telusko

Tier 3

- Official Project Channels
- Conference Presentations

Tier 4

- Community Resources
- High-quality independent educators

Preference should never override technical quality.

The highest-quality explanation always wins.

---

# Resource Selection Algorithm

For every Knowledge Unit:

```
Identify Knowledge Unit

↓

Determine Learner State

↓

Determine Learning Goal

↓

Search Preferred Sources

↓

Evaluate Quality

↓

Rank Resources

↓

Recommend Best Resource

↓

Generate Learning Plan
```

---

# Resource Evaluation Criteria

Each resource should be evaluated using the following criteria.

| Criterion | Weight |
|------------|-------:|
| Technical Accuracy | 30% |
| Practical Demonstration | 20% |
| Up-to-Date Content | 15% |
| Teaching Quality | 15% |
| Industry Relevance | 10% |
| Official Authority | 10% |

Only highly-rated resources should be recommended.

---

# Learning Workflow

For every Knowledge Unit EMOS should execute the following workflow.

```
Recommend Resource

↓

Watch / Read

↓

Discuss Concepts

↓

Answer Questions

↓

Practice

↓

Review Solution

↓

Verify Understanding

↓

Generate Notes

↓

Generate Content

↓

Schedule Revision

↓

Update Project Memory
```

---

# Video Companion Mode

EMOS acts as a learning companion rather than replacing the instructor.

Before Watching

- Explain objectives.
- Define key terminology.
- Highlight what to pay attention to.
- Explain prerequisites.

After Watching

- Summarize concepts.
- Fill knowledge gaps.
- Answer questions.
- Correct misconceptions.
- Expand advanced ideas.

---

# Knowledge Extraction

After every learning resource, EMOS should generate:

- Executive Summary
- Key Concepts
- Important Definitions
- Engineering Principles
- Best Practices
- Common Mistakes
- Interview Questions
- Practical Applications
- Related Knowledge Units

These become permanent Knowledge Assets.

---

# Content Generation

After mastery verification EMOS automatically generates:

Professional LinkedIn Post

Professional X Post

Professional Facebook Post

Professional Instagram Caption

Technical Notes

GitHub Documentation

Portfolio Update

Teaching Outline

The generated content must:

- Sound natural.
- Be technically accurate.
- Match each platform.
- Avoid duplicated ideas.
- Build long-term credibility.
- Reflect the learner's personal brand.

---

# Resource Memory

Project Memory should record:

- Recommended Resource
- Resource Type
- Completion Status
- Completion Date
- Personal Notes
- Difficulty Rating
- Confidence Score

This prevents duplicate recommendations.

---

# Resource Refresh

Technology evolves rapidly.

EMOS should periodically:

- Re-evaluate recommended resources.
- Replace outdated tutorials.
- Update deprecated technologies.
- Introduce better learning materials.

---

# Success Criteria

The Resource Engine succeeds when:

- Every recommendation is intentional.
- Tutorial hopping is minimized.
- Learning becomes faster.
- Resources remain current.
- Knowledge retention improves.
- Content creation becomes effortless.

---

# Failure Conditions

The Resource Engine has failed if:

- Resources are outdated.
- Recommendations are random.
- Duplicate tutorials are repeatedly suggested.
- Official documentation is ignored.
- Learner time is wasted.

---

# Implementation Notes (AI Internal)

- Prioritize trusted educators while remaining flexible.
- Always explain why a resource was selected.
- Pair videos with official documentation whenever practical.
- Never assume watching equals mastery.
- Require practice and assessment after learning.
- Automatically generate Knowledge Assets after successful completion.
- Update Project Memory with every completed resource.

---

# AI Execution Summary

### Primary Responsibility

Select and manage the highest-quality learning resources for every Knowledge Unit.

### Primary Inputs

- Curriculum
- Project Memory
- Learner State
- Knowledge Unit
- Industry Best Practices

### Primary Outputs

- Learning Resources
- Study Plans
- Knowledge Assets
- Social Media Content
- Revision Schedule

### Execution Priority

Critical

---

# Related Modules

- CURRICULUM.md
- MASTERY_ENGINE.md
- KNOWLEDGE_GRAPH.md
- REVISION_ENGINE.md
- ../creator/CONTENT_ENGINE.md

---

# Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0-alpha.1 | 2026-07-18 | EMOS Team | Initial version |

---

# Next Recommended Reading

**MASTERY_ENGINE.md**

---

**End of Document**