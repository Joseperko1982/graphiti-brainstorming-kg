## Instructions for Using Graphiti's Brainstorming Knowledge Graph MCP Tools

### Overview

This Graphiti MCP server is configured for brainstorming knowledge graphs with specialized entity types designed to capture ideas, decisions, and their relationships during creative sessions.

### Available Entity Types

When using `--use-custom-entities`, you have access to these entity types:
- **Idea**: Creative concepts and solutions
- **Theme**: Broader topics that group related ideas
- **Stakeholder**: People or groups involved in or affected by ideas
- **Constraint**: Limitations, requirements, or boundaries
- **Resource**: Available assets, tools, or capabilities
- **Question**: Open questions needing exploration
- **Decision**: Key decisions made during brainstorming
- **Action**: Next steps or tasks arising from ideas
- **Insight**: Key learnings or realizations
- **Session**: Brainstorming session metadata

### Before Starting Any Brainstorming Task

- **Always search first:** Use `search_nodes` to look for existing ideas, themes, constraints, and stakeholders relevant to your current topic.
- **Search for relationships:** Use `search_facts` to discover how ideas connect, what constraints affect them, and which stakeholders are involved.
- **Filter by entity type:** Specify entity types like `Idea`, `Theme`, `Constraint`, `Stakeholder` in your searches for targeted results.
- **Check session history:** Look for previous `Session` entities to understand past brainstorming context.

### Always Capture New Information Immediately

#### Ideas
- **Capture every idea:** When users express new concepts, immediately use `add_episode` to store them as `Idea` entities.
- **Include key details:** Name, description, category (feature/solution/problem/opportunity), priority, status, and creator.
- **Tag appropriately:** Use tags to make ideas easily discoverable later.

#### Relationships
- **Connect ideas naturally:** When ideas build on, conflict with, or complement each other, mention these relationships in your observations.
- **Link to themes:** Connect ideas to broader themes they belong to.
- **Document constraints:** When constraints limit ideas, explicitly capture these relationships.
- **Track stakeholder involvement:** Note who proposed ideas and who they impact.

#### Session Management
- **Create session entities:** At the start of brainstorming, create a `Session` entity with participants, objectives, and session type.
- **Update session outcomes:** At the end, update the session with what was achieved.

### During Brainstorming Work

#### Idea Development
- **Respect constraints:** Always check what constraints affect ideas before making recommendations.
- **Build on existing ideas:** Look for opportunities to extend or improve previous concepts.
- **Track idea evolution:** Update idea status as they progress from raw → refined → validated → implemented.

#### Decision Making
- **Document decisions:** When choices are made, create `Decision` entities with rationale and alternatives considered.
- **Convert to actions:** Turn decisions into specific `Action` items with owners and deadlines.

#### Question Tracking
- **Capture open questions:** When uncertainties arise, create `Question` entities to track what needs exploration.
- **Update question status:** Mark questions as answered or deferred as appropriate.

### Advanced Usage Patterns

#### Stakeholder Analysis
- **Map influence:** Track stakeholder influence levels (high/medium/low) and interests.
- **Consider impact:** When proposing ideas, consider which stakeholders they affect.

#### Resource Planning
- **Inventory resources:** Document available human, technical, financial, and physical resources.
- **Check availability:** Before committing to ideas, verify required resources are available.

#### Insight Generation
- **Capture patterns:** When you notice recurring themes or patterns, create `Insight` entities.
- **Document risks and opportunities:** Use insights to highlight potential issues or benefits.

#### Constraint Management
- **Categorize constraints:** Label as technical, budget, time, regulatory, or resource constraints.
- **Assess severity:** Mark constraints as hard, soft, or flexible to guide decision-making.

### Search and Query Strategies

#### Finding Related Content
```
search_nodes(query="AI features", entity_types=["Idea", "Theme"])
search_facts(query="budget constraints", fact_types=["CONSTRAINED_BY"])
```

#### Status-Based Queries
```
search_nodes(query="pending actions", entity_types=["Action"], filters={"status": "pending"})
search_nodes(query="open questions", entity_types=["Question"], filters={"status": "open"})
```

#### Temporal Analysis
- Use group_id to separate different brainstorming initiatives
- Leverage Graphiti's temporal features to track idea evolution over time

### Relationship Types to Look For

- **BUILDS_ON**: One idea extends another
- **CONFLICTS_WITH**: Mutually exclusive ideas
- **COMPLEMENTS**: Ideas that work well together
- **CONSTRAINED_BY**: Ideas limited by constraints
- **PROPOSED_BY**: Stakeholder-idea relationships
- **IMPACTS**: How ideas affect stakeholders
- **BELONGS_TO**: Ideas belonging to themes
- **RAISES**: Ideas that raise questions
- **LEADS_TO**: Decisions that create actions

### Best Practices

1. **Session Organization**
   - Use unique group_id for each brainstorming initiative
   - Create Session entity at the start with clear objectives

2. **Idea Lifecycle Management**
   - Start with raw ideas and progressively refine them
   - Track status changes over time
   - Document the reasoning behind status updates

3. **Stakeholder Engagement**
   - Always consider who proposed ideas and who they impact
   - Track stakeholder interests to predict support/resistance

4. **Constraint Awareness**
   - Document constraints early in the process
   - Regularly check if new ideas violate existing constraints
   - Distinguish between hard and soft constraints

5. **Action Orientation**
   - Convert decisions into specific, actionable items
   - Assign clear owners and deadlines
   - Track action progress regularly

6. **Knowledge Building**
   - Capture insights as they emerge
   - Look for patterns across multiple sessions
   - Build on previous brainstorming work

### Integration Tips

- **Natural language capture:** Describe relationships naturally in observations (e.g., "This idea builds on the previous search concept")
- **Batch operations:** When importing existing brainstorming data, use multiple observations to populate the graph
- **Cross-session learning:** Reference previous sessions and their outcomes when starting new ones

**Remember:** This knowledge graph is designed to capture the full context of creative collaboration. Use it to build institutional memory around brainstorming, track idea evolution, and make informed decisions based on past insights and constraints.
