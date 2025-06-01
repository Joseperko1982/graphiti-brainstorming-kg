# Brainstorming Knowledge Graph System for Graphiti MCP

## Overview

This system adapts the Graphiti MCP framework to create a specialized brainstorming knowledge graph that captures ideas, concepts, and their relationships during creative sessions.

## Custom Entity Types for Brainstorming

Based on Graphiti's support for custom entity types, here's a suggested schema of entities optimized for brainstorming:

### 1. Core Brainstorming Entities

```python
# 1. Idea Entity
class Idea(BaseEntity):
    """
    Represents a single creative idea or concept
    """
    name: str
    description: str
    category: str  # e.g., "feature", "solution", "problem", "opportunity"
    priority: Optional[str]  # "high", "medium", "low"
    status: str  # "raw", "refined", "validated", "implemented"
    created_by: str
    created_at: datetime
    tags: List[str]

# 2. Theme Entity
class Theme(BaseEntity):
    """
    Groups related ideas under broader themes or topics
    """
    name: str
    description: str
    scope: str  # "strategic", "tactical", "operational"
    
# 3. Stakeholder Entity
class Stakeholder(BaseEntity):
    """
    People or groups involved in or affected by ideas
    """
    name: str
    role: str
    influence_level: str  # "high", "medium", "low"
    interests: List[str]

# 4. Constraint Entity
class Constraint(BaseEntity):
    """
    Limitations, requirements, or boundaries
    """
    name: str
    type: str  # "technical", "budget", "time", "regulatory", "resource"
    severity: str  # "hard", "soft", "flexible"
    description: str

# 5. Resource Entity
class Resource(BaseEntity):
    """
    Available assets, tools, or capabilities
    """
    name: str
    type: str  # "human", "technical", "financial", "physical"
    availability: str
    capacity: Optional[float]

# 6. Question Entity
class Question(BaseEntity):
    """
    Open questions or areas needing exploration
    """
    text: str
    category: str  # "clarification", "exploration", "validation"
    priority: str
    status: str  # "open", "answered", "deferred"

# 7. Decision Entity
class Decision(BaseEntity):
    """
    Key decisions made during brainstorming
    """
    description: str
    rationale: str
    alternatives_considered: List[str]
    decision_maker: str
    date: datetime

# 8. Action Entity
class Action(BaseEntity):
    """
    Next steps or tasks arising from ideas
    """
    description: str
    owner: str
    due_date: Optional[datetime]
    status: str  # "pending", "in_progress", "completed"
    priority: str

# 9. Insight Entity
class Insight(BaseEntity):
    """
    Key learnings or realizations
    """
    description: str
    type: str  # "pattern", "gap", "opportunity", "risk"
    evidence: List[str]

# 10. Session Entity
class Session(BaseEntity):
    """
    Brainstorming session metadata
    """
    name: str
    date: datetime
    participants: List[str]
    objectives: List[str]
    outcomes: List[str]
    session_type: str  # "ideation", "problem_solving", "planning"
```

## Relationship Types

Define meaningful relationships between entities:

```python
# Relationship definitions
RELATIONSHIPS = {
    # Idea relationships
    "BUILDS_ON": "One idea extends or improves another",
    "CONFLICTS_WITH": "Ideas that are mutually exclusive",
    "COMPLEMENTS": "Ideas that work well together",
    "REQUIRES": "Dependency relationship",
    
    # Theme relationships
    "BELONGS_TO": "Entity belongs to a theme",
    "RELATES_TO": "Loose association between entities",
    
    # Stakeholder relationships
    "PROPOSED_BY": "Stakeholder proposed an idea",
    "IMPACTS": "Idea affects stakeholder",
    "OWNS": "Stakeholder owns an action/decision",
    
    # Constraint relationships
    "CONSTRAINED_BY": "Entity limited by constraint",
    "VIOLATES": "Idea conflicts with constraint",
    
    # Resource relationships
    "USES": "Entity requires resource",
    "PROVIDES": "Resource enables capability",
    
    # Question relationships
    "RAISES": "Entity raises a question",
    "ANSWERS": "Entity provides answer to question",
    
    # Decision relationships
    "RESULTED_IN": "Decision led to outcome",
    "BASED_ON": "Decision based on evidence/idea",
    
    # Action relationships
    "GENERATES": "Entity creates action item",
    "BLOCKS": "Dependency blocking relationship",
    
    # Session relationships
    "OCCURRED_IN": "Entity created during session",
    "PRECEDED_BY": "Temporal relationship"
}
```

## Implementation with Graphiti MCP

### 1. Configure Custom Entities

```python
# In your Graphiti MCP configuration
custom_entities = [
    Idea,
    Theme,
    Stakeholder,
    Constraint,
    Resource,
    Question,
    Decision,
    Action,
    Insight,
    Session
]

# Enable custom entities
mcp_server_config = {
    "use_custom_entities": True,
    "entity_types": custom_entities
}
```

### 2. Episode Structure for Brainstorming

Structure your brainstorming data as episodes:

```json
{
    "episode_name": "Product Feature Brainstorming",
    "episode_body": {
        "session": {
            "name": "Q4 Feature Planning",
            "type": "ideation",
            "participants": ["Alice", "Bob", "Charlie"]
        },
        "ideas": [
            {
                "name": "AI-powered search",
                "description": "Implement semantic search using embeddings",
                "category": "feature",
                "proposed_by": "Alice"
            }
        ],
        "constraints": [
            {
                "name": "Q4 Budget",
                "type": "financial",
                "severity": "hard"
            }
        ],
        "relationships": [
            {
                "from": "AI-powered search",
                "to": "Q4 Budget",
                "type": "CONSTRAINED_BY"
            }
        ]
    },
    "source": "brainstorming_session",
    "source_description": "Structured brainstorming data"
}
```

### 3. Query Patterns for Brainstorming

Common queries for the knowledge graph:

```python
# Find all ideas related to a theme
search_nodes(
    query="customer experience improvements",
    entity_types=["Idea", "Theme"]
)

# Find constraints affecting an idea
search_facts(
    query="budget constraints for AI features",
    fact_types=["CONSTRAINED_BY", "VIOLATES"]
)

# Track idea evolution
search_nodes(
    query="search feature iterations",
    entity_types=["Idea"],
    group_id="product_planning"
)

# Find actionable items
search_nodes(
    query="pending actions from last session",
    entity_types=["Action"],
    filters={"status": "pending"}
)
```

## Best Practices

### 1. Session Management
- Create a new `group_id` for each major brainstorming initiative
- Use consistent naming conventions for entities
- Tag ideas with session identifiers for temporal tracking

### 2. Relationship Capture
- Document why ideas connect (rationale in observations)
- Capture both positive and negative relationships
- Track idea lineage through BUILDS_ON relationships

### 3. Incremental Updates
- Add new ideas as separate episodes
- Update idea status through new observations
- Maintain historical context with temporal queries

### 4. Integration with MCP Clients

Configure in your MCP client (e.g., Cursor):

```json
{
    "mcpServers": {
        "brainstorming-kg": {
            "command": "python",
            "args": [
                "graphiti_mcp_server.py",
                "--transport", "sse",
                "--use-custom-entities",
                "--group-id", "brainstorming-2024"
            ],
            "env": {
                "NEO4J_URI": "bolt://localhost:7687",
                "NEO4J_USER": "neo4j",
                "NEO4J_PASSWORD": "your-password",
                "OPENAI_API_KEY": "your-api-key"
            }
        }
    }
}
```

## Advanced Features

### 1. Idea Clustering
Use graph algorithms to identify idea clusters:
- Community detection for theme discovery
- Centrality analysis for key ideas
- Path analysis for dependency chains

### 2. Temporal Analysis
Track idea evolution over time:
- Version control for refined ideas
- Decision history tracking
- Progress monitoring for actions

### 3. Impact Analysis
Understand ripple effects:
- Stakeholder impact assessment
- Constraint violation detection
- Resource allocation optimization

### 4. Automated Insights
Generate insights through:
- Pattern detection in idea relationships
- Gap analysis between themes
- Conflict resolution suggestions

## Prompts for Effective Use

When using the brainstorming knowledge graph with an AI assistant:

```
"Before we begin brainstorming, search for any existing ideas related to [topic] in our knowledge graph."

"Capture this new idea and connect it to the relevant theme and constraints."

"What questions remain unanswered from our last brainstorming session?"

"Show me all ideas that conflict with our budget constraints."

"Generate a summary of actionable items from today's session."
```

## Conclusion

This brainstorming knowledge graph system leverages Graphiti's temporal capabilities to create a powerful tool for capturing, organizing, and analyzing creative sessions. The custom entity types are designed to capture the full context of brainstorming while maintaining flexibility for different use cases.

Remember to:
- Start with the most essential entity types for your use case
- Iterate based on actual usage patterns
- Use the temporal features to track idea evolution
- Leverage the graph structure for discovering unexpected connections