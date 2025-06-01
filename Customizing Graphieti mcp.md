Customizing Graphiti for Brainstorming Workflows

Graphiti Architecture and MCP Integration

Zep’s Graphiti is a temporal knowledge graph framework designed for AI agents. It ingests data (text, messages, JSON) and represents facts as nodes (entities) and edges (relationships). Graphiti uses Neo4j and LLMs (e.g., GPT-4) to extract and link entities, supporting real-time memory and historical context.

The Model Context Protocol (MCP) server exposes Graphiti’s features to AI agents via a structured API (FastAPI or STDIO). The MCP enables agents to add/retrieve episodes, search the graph, and manage state. This cleanly separates the agent’s reasoning from memory management.

Integration flow:

MCP server instantiates Graphiti and an LLM client.

Defines tools (add_episode, search_nodes, etc.) via FastMCP.

Tools are registered for structured agent use.

Forking and Setting Up the MCP Server

Clone the repo: Fork getzep/graphiti, focus on the mcp_server/ folder.

Install requirements: Python 3.10+, Neo4j 5.x, OpenAI API key.

Run server:

uv run graphiti_mcp_server.py  # Or use Docker

Configure: Add .env with:

OPENAI_API_KEY=sk-...
MODEL_NAME=gpt-4
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=...

# Customizing Graphiti MCP for Brainstorming Knowledge Graphs

## Overview

This document describes how to use the customized Graphiti MCP server for creating and managing brainstorming knowledge graphs. The server has been enhanced with specialized entity types designed for capturing ideas, decisions, and their relationships during creative sessions.

## Entity Types

The following entity types are now available when running with `--use-custom-entities`:

### 1. **Idea**
- **Purpose**: Capture individual creative ideas or concepts
- **Fields**:
  - `name`: Title of the idea
  - `description`: Detailed description
  - `category`: Type (feature, solution, problem, opportunity)
  - `priority`: High, medium, or low
  - `status`: raw, refined, validated, or implemented
  - `created_by`: Creator's name
  - `tags`: Associated tags

### 2. **Theme**
- **Purpose**: Group related ideas under broader topics
- **Fields**:
  - `name`: Theme name
  - `description`: What the theme encompasses
  - `scope`: strategic, tactical, or operational

### 3. **Stakeholder**
- **Purpose**: Track people or groups involved
- **Fields**:
  - `name`: Stakeholder name
  - `role`: Position or role
  - `influence_level`: high, medium, or low
  - `interests`: List of concerns/interests

### 4. **Constraint**
- **Purpose**: Document limitations and boundaries
- **Fields**:
  - `name`: Constraint name
  - `type`: technical, budget, time, regulatory, or resource
  - `severity`: hard, soft, or flexible
  - `description`: Detailed explanation

### 5. **Resource**
- **Purpose**: Track available assets and capabilities
- **Fields**:
  - `name`: Resource name
  - `type`: human, technical, financial, or physical
  - `availability`: Current status
  - `capacity`: Optional quantity

### 6. **Question**
- **Purpose**: Capture open questions needing exploration
- **Fields**:
  - `text`: The question
  - `category`: clarification, exploration, or validation
  - `priority`: Priority level
  - `status`: open, answered, or deferred

### 7. **Decision**
- **Purpose**: Document key decisions made
- **Fields**:
  - `description`: What was decided
  - `rationale`: Why it was decided
  - `alternatives_considered`: Other options evaluated
  - `decision_maker`: Who made the decision

### 8. **Action**
- **Purpose**: Track next steps and tasks
- **Fields**:
  - `description`: What needs to be done
  - `owner`: Responsible person
  - `due_date`: Optional deadline (ISO format)
  - `status`: pending, in_progress, or completed
  - `priority`: Priority level

### 9. **Insight**
- **Purpose**: Capture key learnings and realizations
- **Fields**:
  - `description`: The insight
  - `type`: pattern, gap, opportunity, or risk
  - `evidence`: Supporting evidence list

### 10. **Session**
- **Purpose**: Track brainstorming session metadata
- **Fields**:
  - `name`: Session name
  - `date`: Session date (ISO format)
  - `participants`: List of attendees
  - `objectives`: Session goals
  - `outcomes`: What was achieved
  - `session_type`: ideation, problem_solving, or planning

## Running the Server

### Basic Setup

1. Ensure you have Neo4j running and accessible
2. Set up your environment variables:
   ```bash
   export NEO4J_URI="bolt://localhost:7687"
   export NEO4J_USER="neo4j"
   export NEO4J_PASSWORD="your-password"
   export OPENAI_API_KEY="your-api-key"
   ```

3. Run the server with custom entities enabled:
   ```bash
   python graphiti_mcp_server.py --use-custom-entities --group-id "brainstorming-session-1"
   ```

### Command Line Options

- `--use-custom-entities`: Enable the brainstorming entity types
- `--group-id`: Specify a namespace for your brainstorming session
- `--transport`: Choose between 'sse' (default) or 'stdio'
- `--model`: Specify the LLM model to use
- `--temperature`: Set LLM temperature (0.0-2.0)

## MCP Client Configuration

### For Cursor/VSCode

Add to your MCP settings:

```json
{
  "mcpServers": {
    "brainstorming-graphiti": {
      "command": "python",
      "args": [
        "/path/to/graphiti_mcp_server.py",
        "--transport", "sse",
        "--use-custom-entities",
        "--group-id", "my-brainstorming-project"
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

## Usage Examples

### Adding Ideas

```python
# Through MCP client
await mcp.add_observation({
  "observation": "We should implement an AI-powered search feature that learns from user behavior",
  "source": "product_brainstorming",
  "source_description": "Q4 planning session"
})
```

### Creating Relationships

When adding observations, mention relationships naturally:
- "This idea builds on the previous search enhancement concept"
- "This conflicts with our budget constraint of $50k"
- "Sarah proposed this idea during the morning session"

### Querying the Graph

```python
# Find all ideas in a category
await mcp.search_nodes({
  "query": "AI features",
  "entity_types": ["Idea"],
  "group_id": "my-brainstorming-project"
})

# Find constraints affecting ideas
await mcp.search_facts({
  "query": "budget limitations",
  "fact_types": ["CONSTRAINED_BY"],
  "group_id": "my-brainstorming-project"
})

# Get all pending actions
await mcp.search_nodes({
  "query": "pending tasks",
  "entity_types": ["Action"],
  "filters": {"status": "pending"}
})
```

## Best Practices

1. **Session Management**
   - Use a unique `group_id` for each brainstorming initiative
   - Create a Session entity at the start to track metadata

2. **Idea Evolution**
   - Start with raw ideas and update their status as they develop
   - Use the BUILDS_ON relationship to show idea lineage

3. **Constraint Tracking**
   - Document constraints early in the process
   - Link ideas to constraints they violate or respect

4. **Action Items**
   - Convert decisions into actionable items with clear owners
   - Update action status regularly

5. **Temporal Tracking**
   - Graphiti's temporal features automatically track when entities are created/modified
   - Use this to analyze idea evolution over time

## Advanced Features

### Batch Import

For existing brainstorming data:

```python
observations = [
  {
    "observation": "Idea: Implement voice search. Category: feature. Priority: high",
    "source": "imported_ideas"
  },
  {
    "observation": "Budget constraint: Maximum $100k for Q4 development",
    "source": "imported_constraints"
  }
]

for obs in observations:
  await mcp.add_observation(obs)
```

### Analysis Queries

- **Idea Clusters**: Find related ideas through shared themes
- **Constraint Impact**: Identify which ideas are blocked by constraints
- **Action Dependencies**: Track which actions depend on decisions
- **Stakeholder Involvement**: See which stakeholders are connected to which ideas

## Troubleshooting

1. **Entity Extraction Issues**
   - Ensure `--use-custom-entities` flag is set
   - Check that observations mention entity types clearly

2. **Relationship Creation**
   - Relationships are inferred from natural language
   - Be explicit about connections in your observations

3. **Performance**
   - Use specific `group_id` values to isolate sessions
   - Query with entity type filters for faster results

## Future Enhancements

Consider extending the system with:
- Custom relationship types specific to your domain
- Additional entity types (e.g., Milestone, Risk, Assumption)
- Integration with project management tools
- Automated insight generation based on graph patterns

Replace Programming Models with Brainstorming Entities

In graphiti_mcp_server.py, replace Requirement, Preference, etc. with brainstorming entities like Idea, Topic, or Concept.

Example: Custom Idea Entity

from pydantic import BaseModel, Field
from typing import List

class Idea(BaseModel):
    """An Idea captured during brainstorming sessions."""
    description: str = Field(..., description="The content of the idea or suggestion.")
    tags: List[str] = Field(default_factory=list, description="Optional tags or categories for the idea.")

ENTITY_TYPES = {
    "Idea": Idea,
}

Run MCP with:

python graphiti_mcp_server.py --use-custom-entities

Input/Output Flow for Brainstorming

Adding Ideas

Use add_episode() with:

episode_body: The idea text

group_id: Project/session name (e.g., "brainstorm_alpha")

Extraction

LLM parses episodes and creates Idea nodes and edges (e.g., “combines”, “inspired_by”) automatically.

Searching Ideas

Use:

search_nodes(query="mobile app productivity")
search_facts(query="Idea A and Idea B")

Use group_id for scope. Clustering is automatic via client.build_communities().

Tagging & Linking

Tagging Options

Embed tags in idea text using hashtags.

Add new episodes: "Tag idea X with 'UI'"

Extend MCP with tag_node() function (manual).

Use group_id as a one-tag namespace.

Linking Ideas

Let LLM extract relations or define them:

Add sentence: "Idea X builds on Idea Y"

Add edge manually using graphiti_client.add_entity_edge()

Key Code Areas to Modify

ENTITY_TYPES: Define custom models

Model docstrings: Update instructions

GRAPHITI_MCP_INSTRUCTIONS: Customize tool descriptions for brainstorming

search_nodes, add_episode: Check type references, update filters

Add tools like link_nodes, tag_node if needed

Final Thoughts

This setup creates a dynamic, persistent memory system for brainstorming. Agents can:

Store and retrieve ideas

Cluster them by themes

Link related concepts

Iterate on ideas with full context

References

Graphiti GitHub

Zep Docs: Entity Types

Graphiti + Cursor IDE

Graphiti Community Detection

By forking and customizing Graphiti as described, you’ll create a flexible memory backend tailored for creative ideation and brainstorming workflows with AI agents.