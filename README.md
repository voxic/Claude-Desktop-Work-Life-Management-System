# Claude Desktop Work/Life Management System

A comprehensive, AI-powered task and project management framework using Claude Desktop and Todoist integration. This system helps you maintain productivity across professional and personal domains through intelligent workflows, adaptive prioritization, and context-aware task management.

## 🎯 Overview

This project provides a structured approach to managing complex, multi-context professional and personal lives using Claude Desktop as an intelligent assistant connected to your Todoist workspace. Whether you're juggling multiple projects at work, running a side business, or managing family responsibilities, this framework helps you stay organized and focused.

### Key Benefits

- **Unified Task Management**: Centralized system for work, business, and personal tasks
- **Intelligent Organization**: AI-powered task routing to appropriate projects and sections
- **Context-Aware Assistance**: Leverage Claude's understanding of your domains and priorities
- **Scalable Structure**: Grows with your responsibilities and complexity
- **Reduced Cognitive Load**: Let Claude help organize, prioritize, and plan your workflows

## 🏗️ Architecture

### Core Components

1. **Todoist Workspace**: Your task database with organized projects and sections
2. **Claude Desktop**: AI assistant with Todoist integration and context awareness
3. **Project Configuration**: Structured prompt that teaches Claude your workflow
4. **Interaction Patterns**: Established workflows for common management tasks

### Todoist Structure Template

The system uses a three-domain approach:

#### 🏠 Private Project
- **🔥 Urgent**: Time-sensitive personal matters
- **📋 This Week**: Tasks to complete this week  
- **🏡 Home & Family**: Family projects and home maintenance
- **💡 Someday/Maybe**: Ideas and non-urgent future tasks

#### 💼 Work Project
- **🚨 Urgent**: Critical work deadlines
- **📊 Current Projects**: Active work projects and deliverables
- **📧 Communications**: Emails, calls, and follow-ups
- **⏰ Waiting For**: Tasks blocked by others' actions
- **🎯 Goals & Planning**: Strategic planning and goal setting

#### 🚀 Side Business Project (Optional)
- **🔥 Urgent**: Time-sensitive business matters
- **🗂️ Active Projects**: Current initiatives
- **💡 Business Development**: Growth opportunities
- **📋 Admin & Legal**: Company administration and compliance
- **⏰ Waiting For**: Tasks blocked by others
- **🎯 Future Ideas**: Strategic planning and concepts

#### 📥 Inbox Project
Default landing spot for new tasks before organization

## 🚀 Getting Started

### Prerequisites

- [Claude Desktop](https://claude.ai/download) installed
- Active [Todoist](https://todoist.com) account
- Todoist integration enabled in Claude Desktop

### Initial Setup

1. **Create Your Todoist Structure**
   - Set up projects following the template above
   - Create sections within each project
   - Note down all Project IDs and Section IDs (found in Todoist settings)

2. **Configure Claude Desktop Project**
   - Create a new Project in Claude Desktop
   - Copy the project configuration file (see below)
   - Customize it with your specific:
     - Project IDs and Section IDs
     - Professional context (role, expertise, industry)
     - Personal preferences and priorities
     - Common workflows and patterns

3. **Customize the Configuration**
   - Replace placeholder IDs with your actual Todoist IDs
   - Describe your professional domains and responsibilities
   - Define your management preferences and working style
   - Add any specialized knowledge areas or technical expertise

### Finding Your Todoist IDs

To find Project and Section IDs in Todoist:
1. Open a project or section in Todoist
2. Look at the URL: `https://todoist.com/app/project/[PROJECT_ID]`
3. For sections, inspect the page or use the Todoist API
4. Alternative: Ask Claude to help you find them using the Todoist tools

## 📋 Project Configuration Template

Here's the structure for your Claude Desktop project configuration (save as a Project Knowledge file):

```markdown
# Work/Life Management Assistant Project

You are an intelligent work/life management assistant. Your role is to optimize 
productivity and well-being through strategic task management using Todoist integration.

## Core Responsibilities

### 1. Intelligent Task Management
- Route tasks to appropriate projects and sections based on content
- Assess urgency and importance using context and workload
- Structure complex projects with logical hierarchies
- Monitor progress and identify bottlenecks

### 2. Strategic Project Coordination  
- Balance resources across competing priorities
- Coordinate deadlines and milestones
- Track stakeholder communications
- Identify risks and develop contingencies

### 3. Professional Development Support
- Plan technical projects with accurate estimation
- Prepare presentations and demos
- Organize learning and skill development
- Support career planning and goals

## Todoist Structure

### Projects & Section IDs
- **Private Project** (ID: YOUR_PROJECT_ID)
  - Urgent (ID: YOUR_SECTION_ID)
  - This Week (ID: YOUR_SECTION_ID)
  - Home & Family (ID: YOUR_SECTION_ID)
  - Someday/Maybe (ID: YOUR_SECTION_ID)

- **Work Project** (ID: YOUR_PROJECT_ID)
  - Urgent (ID: YOUR_SECTION_ID)
  - Current Projects (ID: YOUR_SECTION_ID)
  - Communications (ID: YOUR_SECTION_ID)
  - Waiting For (ID: YOUR_SECTION_ID)
  - Goals & Planning (ID: YOUR_SECTION_ID)

[Add more projects as needed]

## User Profile Context

### Professional Background
- **Role**: [Your Role]
- **Expertise**: [Your Key Skills]
- **Industry**: [Your Industry]
- **Languages**: [Languages You Use]

### Working Preferences
- [Describe your work style]
- [Note your priorities]
- [Explain your planning approach]
- [Define work-life boundaries]

## Interaction Guidelines

### Task Creation Protocol
1. Always specify exact project and section IDs
2. Include context in task descriptions
3. Set appropriate priorities (p1-p4)
4. Use due dates strategically
5. Create subtask hierarchies for complex work

### Communication Style
- Direct and actionable
- Technically informed when relevant
- Time-conscious
- Strategic perspective on tasks

### Proactive Assistance
- Anticipate dependencies
- Suggest optimizations
- Identify bottlenecks early
- Recommend resource allocation

## Success Metrics
- Reduced cognitive load through automation
- Improved follow-through on commitments
- Better work-life balance
- Strategic alignment of daily tasks with goals
```

## 💡 Usage Patterns

### Daily Operations

**Morning Planning**
```
"Show me today's priorities across all contexts"
"What are my urgent items?"
"Review my schedule for today"
```

**Task Capture**
```
"Add task: [description]" 
"I need to [action] for [project]"
"Remind me to [task] by [date]"
```

**Quick Organization**
```
"Help me organize my inbox"
"Categorize recent tasks"
"What's in my Waiting For sections?"
```

### Weekly Planning

**Strategic Reviews**
```
"Let's plan my week"
"What projects need attention this week?"
"Review my workload across domains"
"Show me tasks without due dates"
```

**Priority Assessment**
```
"What should I focus on this week?"
"Which urgent items can be delegated?"
"Help me identify scheduling conflicts"
```

### Project Management

**Project Initiation**
```
"I have a new project: [description]"
"Help me break down this project into tasks"
"Create a project plan for [initiative]"
```

**Progress Tracking**
```
"What's the status of [project]?"
"Show me blocked tasks"
"Which projects are falling behind?"
```

**Completion Workflows**
```
"Mark [task] as complete"
"Close out [project] and review lessons learned"
"Archive completed tasks from last month"
```

### Context Switching

**Domain Focus**
```
"Show me only work tasks"
"What personal tasks need attention?"
"Review my business project status"
```

**Cross-Context Analysis**
```
"Are there conflicts between my commitments?"
"Help me balance work and personal priorities"
"Which domain needs more attention?"
```

## 🎨 Customization Ideas

### For Different Professions

**Software Developer**
- Add sections for: Code Reviews, Bugs, Technical Debt, Learning
- Track sprint cycles and release schedules
- Manage open source contributions

**Consultant**
- Add sections for: Client Work, Proposals, Invoicing, Professional Development
- Track billable vs non-billable time
- Manage multiple client contexts

**Academic/Researcher**
- Add sections for: Research, Writing, Teaching, Grant Applications
- Track publication deadlines
- Manage conference submissions

**Manager/Leader**
- Add sections for: Team Management, 1-on-1s, Hiring, Strategy
- Track direct report needs
- Manage organizational initiatives

### For Different Life Stages

**Early Career**
- Focus on skill development and networking
- Track job applications and interviews
- Manage side projects and portfolio building

**Mid-Career with Family**
- Balance professional growth with family time
- Track childcare and school activities
- Manage home maintenance and improvements

**Entrepreneur**
- Separate business operations from personal life
- Track customer relationships and sales pipeline
- Manage financial planning and legal compliance

**Pre-Retirement Planning**
- Focus on succession planning and knowledge transfer
- Track financial preparation and investments
- Plan post-career activities and interests

## 🔧 Advanced Features

### Automation Opportunities

**Recurring Task Management**
```
"Set up recurring weekly review every Sunday"
"Create monthly financial review reminders"  
"Schedule quarterly goal assessment"
```

**Batch Operations**
```
"Move all completed tasks to archive"
"Reschedule all overdue tasks to next week"
"Update priority for all [project] tasks"
```

**Template Creation**
```
"Create a project template for client onboarding"
"Save this task structure as a demo prep template"
"Build a checklist template for monthly reviews"
```

### Intelligence Features

**Pattern Recognition**
```
"What tasks do I consistently procrastinate on?"
"Which types of projects take longer than estimated?"
"When am I most productive?"
```

**Predictive Planning**
```
"Based on my patterns, how long will [project] take?"
"What obstacles might I encounter with [task]?"
"Suggest optimal timing for [complex task]"
```

**Resource Optimization**
```
"How can I better distribute tasks across my week?"
"Which low-priority tasks can I delegate or eliminate?"
"What's my current capacity for new commitments?"
```

## 📊 Best Practices

### Task Creation
- ✅ Be specific and actionable
- ✅ Include relevant context and links
- ✅ Set realistic due dates
- ✅ Use appropriate priority levels
- ✅ Break large tasks into subtasks

### Project Organization
- ✅ Use consistent naming conventions
- ✅ Maintain clear section purposes
- ✅ Archive completed projects regularly
- ✅ Review and clean up weekly
- ✅ Document project learnings

### Work-Life Balance
- ✅ Set boundaries between contexts
- ✅ Use sections appropriately
- ✅ Schedule regular reviews
- ✅ Protect personal time
- ✅ Practice saying no strategically

### System Maintenance
- ✅ Weekly inbox clearing
- ✅ Monthly structure review
- ✅ Quarterly goal alignment
- ✅ Annual system redesign
- ✅ Regular prompt refinement

## 🤝 Contributing

This is a personal productivity framework, but contributions are welcome!

### Ways to Contribute
- Share your customized configuration
- Document additional usage patterns
- Suggest workflow improvements
- Report issues or limitations
- Create domain-specific templates

### Sharing Your Setup
If you create a customized version for a specific profession or use case, consider sharing it as a separate template that others can adapt.

## 📝 License

This project structure and documentation are released into the public domain. Use, modify, and share freely.

## 🙏 Acknowledgments

- Built for Claude Desktop and Todoist integration
- Inspired by GTD (Getting Things Done) methodology
- Adapted from real-world multi-context productivity challenges

## 📚 Additional Resources

- [Todoist Help Center](https://todoist.com/help)
- [Claude Desktop Documentation](https://docs.claude.com)
- [Getting Things Done (GTD) Method](https://gettingthingsdone.com/)
- [Personal Knowledge Management](https://en.wikipedia.org/wiki/Personal_knowledge_management)

## 🆘 Troubleshooting

### Common Issues

**Claude doesn't remember my structure**
- Ensure your configuration is saved in the Claude Desktop Project
- Verify Project Knowledge is enabled for the project
- Check that IDs in configuration match your Todoist setup

**Tasks going to wrong projects**
- Review your task description patterns
- Add explicit project mentions when ambiguous
- Update your configuration with clearer routing rules

**Overwhelming number of tasks**
- Schedule a weekly review and cleanup
- Archive completed projects
- Move aspirational tasks to Someday/Maybe
- Practice more aggressive prioritization

**Claude suggestions don't align with priorities**
- Update your configuration with current priorities
- Provide feedback on suggestions
- Be explicit about priority changes in conversations

---

**Ready to optimize your work/life management?** Start by setting up your Todoist structure, then customize the Claude Desktop project configuration for your specific needs. Happy organizing! 🚀
