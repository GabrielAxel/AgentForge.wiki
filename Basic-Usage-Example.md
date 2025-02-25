import os
from agentforge import Agent, AgentSystem

# Ensure your OpenAI API key is set
openai_key = os.environ.get("OPENAI_API_KEY", "YOUR_FALLBACK_KEY")

# Create agents
agent1 = Agent(name="ResearchAgent", role="Researcher")
agent2 = Agent(name="PlanningAgent", role="Planner")

# Create a system and add agents
system = AgentSystem(api_key=openai_key)
system.add_agent(agent1)
system.add_agent(agent2)

# Simple round of communication
messages = [
    "What do we need to research to plan a trip to Mars?"
]

responses = system.run_conversation(messages)
print("System Responses:", responses)


Explanation:

Agent: Represents a single agent with a specific role (e.g., “Researcher”).
AgentSystem: Manages multiple agents and orchestrates communication.

