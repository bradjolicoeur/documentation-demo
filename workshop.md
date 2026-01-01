# GitHub Copilot Documentation Workshop

## Overview

Welcome to this hands-on workshop where you'll learn how to leverage GitHub Copilot and instruction files to create professional documentation efficiently and consistently. This workshop demonstrates how combining AI assistance with structured instruction files ensures high-quality, standardized documents across your organization.

## Workshop Duration
Approximately 90 minutes

## Prerequisites
- GitHub Copilot enabled in VS Code
- Access to this repository
- Basic familiarity with markdown

---

## Table of Contents
1. [Understanding Copilot Instructions](#understanding-copilot-instructions)
2. [Exercise 1: Creating an Architectural Decision Record (ADR)](#exercise-1-creating-an-adr)
3. [Exercise 2: Writing a Performance Review](#exercise-2-writing-a-performance-review)
4. [Exercise 3: Drafting a Job Posting](#exercise-3-drafting-a-job-posting)
5. [Best Practices and Tips](#best-practices-and-tips)
6. [Troubleshooting](#troubleshooting)

---

## Understanding Copilot Instructions

### What are Copilot Instruction Files?

GitHub Copilot instruction files are markdown documents that provide context-specific guidance to Copilot when working with certain files or directories. They act as "guardrails" that help Copilot understand:

- The purpose and structure of specific document types
- Organizational standards and conventions
- Required sections and formatting
- Tone and style expectations
- Domain-specific terminology and best practices

### How Do They Work?

This repository uses two types of instruction files:

#### 1. **Repository-Level Instructions** (`.github/copilot-instructions.md`)
This file provides general guidance about the entire repository and applies to all Copilot interactions within the workspace.

**Location:** [.github/copilot-instructions.md](.github/copilot-instructions.md)

**Key Features:**
- Repository overview and purpose
- General documentation style guidelines
- Cross-cutting concerns that apply to all document types

#### 2. **Document-Specific Instructions** (`.github/instructions/*.instructions.md`)
These files provide detailed guidance for specific document types and automatically apply when working with matching files.

**Available Instruction Files:**
- [adr.instructions.md](.github/instructions/adr.instructions.md) - Applies to `adr/**/*.md`
- [annual-review.instructions.md](.github/instructions/annual-review.instructions.md) - Applies to `annual-reviews/**/*.md`
- [job-postings.instructions.md](.github/instructions/job-postings.instructions.md) - Applies to `job-postings/**/*.md`

**Key Features:**
- Detailed structure and section requirements
- Writing guidelines and tone specifications
- Content best practices
- Examples and templates
- Common pitfalls to avoid

### The Power of Context-Aware Assistance

When you work on a file that matches a pattern (e.g., creating a new ADR in the `adr/` folder), Copilot automatically applies the relevant instructions. This means:

✅ **Consistency:** Every document follows the same structure and standards  
✅ **Quality:** Best practices are built into the creation process  
✅ **Efficiency:** You don't need to remember all formatting rules  
✅ **Onboarding:** New team members get instant guidance  
✅ **Compliance:** Required sections and legal considerations are automatically included

---

## Exercise 1: Creating an ADR

### Learning Objectives
- Understand the ADR structure and purpose
- Use Copilot to generate a complete ADR with proper formatting
- Learn how instruction files guide content generation

### Background

Architectural Decision Records (ADRs) document important architectural choices made in your project. They capture the context, decision, and consequences of technical decisions.

### Scenario

Your team needs to decide whether to adopt GraphQL or REST for your new API layer. You've decided to go with GraphQL for its flexibility and reduced over-fetching issues.

### Step-by-Step Instructions

#### Step 1: Review the ADR Instructions
1. Open [.github/instructions/adr.instructions.md](.github/instructions/adr.instructions.md)
2. Review the required sections: Title, Status, Context, Decision, Consequences
3. Note the writing guidelines about using active voice and providing sufficient context

#### Step 2: Check the Current ADR Index
1. Open [architectual-decision-records/readme.md](architectual-decision-records/readme.md)
2. Note the existing ADRs (currently ADR-001 and ADR-002)
3. Your new ADR will be ADR-003

#### Step 3: Create a New ADR File
1. Create a new file: `architectual-decision-records/adr-003-adopt-graphql-for-api-layer.md`
2. With the new file open, invoke Copilot Chat (Ctrl+Shift+I / Cmd+Shift+I)

#### Step 4: Use Copilot to Generate the ADR

**Prompt to use:**
```
Create a complete ADR for adopting GraphQL instead of REST for our new API layer. 
We chose GraphQL because of reduced over-fetching, better client flexibility, and 
strong typing. Consider the trade-offs including increased complexity and the 
learning curve for the team.
```

**What to observe:**
- Copilot should automatically follow the ADR structure from the instructions
- The document should include all required sections: Status, Context, Decision, Consequences
- Notice how the tone is technical yet accessible
- The document should use proper markdown formatting

#### Step 5: Review and Refine

After Copilot generates the content:
1. Review each section for completeness
2. Ask Copilot to expand any section that needs more detail:
   - "Add more alternatives considered to the ADR"
   - "Expand the consequences section with specific examples"
3. Verify the formatting matches the existing ADRs

#### Step 6: Update the ADR Index

1. Open [architectual-decision-records/readme.md](architectual-decision-records/readme.md)
2. In Copilot Chat, type: "Add ADR-003 to the index in this readme"
3. Copilot should add a properly formatted entry with the correct link

### 🎯 Success Criteria

- [ ] ADR includes all required sections
- [ ] File naming follows convention: `adr-003-description.md`
- [ ] Content is clear, specific, and includes trade-offs
- [ ] README index is updated with the new ADR
- [ ] Markdown formatting is consistent with existing ADRs

### 💡 Key Takeaways

- Instruction files automatically guide Copilot to follow organizational standards
- You can focus on the decision details while Copilot handles structure and formatting
- The quality of your prompt affects the specificity of the generated content
- Copilot can help with related tasks like updating indexes

---

## Exercise 2: Writing a Performance Review

### Learning Objectives
- Understand the three-document performance review workflow
- Use Copilot to create comprehensive, balanced reviews
- Learn how to align reviews with company values

### Background

Annual performance reviews in this organization follow a three-document process:
1. **Self-review** - Employee's self-assessment
2. **Manager notes** - Manager's private observations and prep notes
3. **Performance review** - Official review combining insights from both

All reviews must address company values: Innovation, Collaboration, Customer Focus, and Integrity.

### Scenario

You're a manager preparing to write the official performance review for one of your team members. You have their self-review and your manager notes already prepared. Now you need to synthesize these into a comprehensive, constructive official review.

### Step-by-Step Instructions

#### Step 1: Review the Performance Review Instructions
1. Open [.github/instructions/annual-review.instructions.md](.github/instructions/annual-review.instructions.md)
2. Review the three-document workflow
3. Note the four company values that should be addressed
4. Review the five standard performance review questions

#### Step 2: Select an Employee and Review Their Documents

Choose either Bob or Jimmy's folder to work with:
- `annual-reviews/bob/`
- `annual-reviews/jimmy/`

1. Open the employee's `self-review.md` and read through it carefully
2. Open the employee's `manager-notes.md` and read through your observations
3. Take note of:
   - Strengths highlighted by both employee and manager
   - Areas where self-assessment differs from manager observations
   - Specific examples and accomplishments mentioned
   - Growth areas and development opportunities

**What to observe:**
- The self-review is written from the employee's perspective (first-person)
- Manager notes are more candid and include observations the employee may not see
- Both documents provide important input for the official review

#### Step 3: Ask Copilot for Questions to Enhance Your Feedback

Before writing the review, use Copilot as a thought partner to strengthen your feedback.

**Prompt to use:**

```
I'm preparing to write a performance review for [employee name]. I have reviewed their 
self-review and my manager notes. Before I write the official review, please ask me 
5-7 thoughtful questions that will help me provide more comprehensive, constructive, 
and actionable feedback. Focus on areas that managers commonly overlook or could 
strengthen in their reviews.
```

**What to observe:**
- Copilot will generate questions that help you think more deeply about:
  - Specific examples and evidence for your observations
  - Impact of the employee's work on the team and organization
  - Concrete, measurable goals for improvement
  - Support and resources the employee needs
  - How the employee demonstrates (or could better demonstrate) company values
  - Career development and growth trajectory

**Action:** Answer these questions in the chat. Your responses will help Copilot generate a more specific, personalized review.

**Important:** After answering the questions, update your manager notes with this additional context:

```
Please add a new section to my manager notes document titled "Additional Reflections" 
that captures my answers to your questions. This will archive my thought process and 
provide valuable context for future reference.
```

This creates a permanent record of your deeper thinking about the employee's performance and development needs.

#### Step 4: Generate the Official Performance Review

1. Create: `annual-reviews/[employee-name]/performance-review.md`
2. Use this prompt (adjust with employee name):

```
Based on the self-review, manager notes, and my answers to your questions, create 
the official performance review for [employee name]. Overall rating: [specify rating 
based on your assessment].
```

**What to observe:**
- Professional, constructive tone appropriate for an official document
- Balances positive feedback with growth areas
- References specific examples from both self-review and manager notes
- Addresses gaps between self-assessment and manager observations
- Includes actionable, measurable goals for the next period
- Explicitly addresses all four company values with examples

#### Step 5: Refine the Review

Ask Copilot to enhance specific sections:
- "Add more specific metrics or evidence for the accomplishments section"
- "Expand the goals section with SMART goals (Specific, Measurable, Achievable, Relevant, Time-bound)"
- "Ensure all feedback on areas for growth is constructive and includes actionable steps"
- "Verify that each company value is addressed with a concrete example"

### 🎯 Success Criteria

- [ ] Reviewed both self-review and manager notes thoroughly
- [ ] Asked Copilot for questions to enhance feedback
- [ ] Provided thoughtful answers to Copilot's questions
- [ ] Performance review is professional, balanced, and constructive
- [ ] All four company values are addressed with specific examples
- [ ] All five standard questions are answered
- [ ] Clear, measurable goals are set for next review period
- [ ] Review synthesizes insights from both self-review and manager notes

### 💡 Key Takeaways

- **Copilot as a thought partner:** Asking Copilot to generate questions before writing helps managers think more deeply and provide better feedback
- **The value of preparation:** Reviewing existing documents first leads to more comprehensive, evidence-based reviews
- **Instruction files ensure consistency:** All reviews follow the same structure and address required elements
- **Multiple perspectives matter:** The three-document workflow captures employee and manager viewpoints
- **Specificity improves quality:** Answering Copilot's questions leads to more concrete, actionable feedback

---

## Exercise 3: Drafting a Job Posting

### Learning Objectives
- Create inclusive, compelling job postings
- Learn how instructions ensure legal compliance
- Understand how to balance requirements and attractiveness

### Background

Job postings must be clear, inclusive, and compliant with employment laws. The instruction files help ensure postings avoid discriminatory language and follow accessibility best practices.

### Scenario

Your team needs to hire a Senior Data Engineer with strong Python and Apache Spark experience. The role is remote and focuses on building data pipelines for machine learning teams.

### Step-by-Step Instructions

#### Step 1: Review the Job Posting Instructions
1. Open [.github/instructions/job-postings.instructions.md](.github/instructions/job-postings.instructions.md)
2. Note the inclusive language guidelines
3. Review the required sections
4. Pay attention to the accessibility best practices

#### Step 2: Create the Job Posting File
1. Create: `job-postings/senior-data-engineer-python-spark.md`

#### Step 3: Generate the Job Posting

Use this prompt in Copilot Chat:

```
Create a job posting for a Senior Data Engineer role. Requirements:

Position Details:
- Remote position (US-based)
- Full-time
- Salary range: $150,000 - $190,000
- Focus on building data pipelines for ML teams

Technical Requirements:
- Strong Python expertise
- Apache Spark experience
- Cloud experience (AWS or GCP)
- SQL and database design
- Experience with data orchestration tools (Airflow, Prefect, etc.)

```

**What to observe:**
- Gender-neutral language throughout
- Clear separation of required vs. preferred qualifications
- Company values naturally integrated
- Accessible formatting with proper headings
- Welcoming, authentic tone

#### Step 4: Review for Inclusivity

Ask Copilot to analyze the posting:
- "Check if any requirements are unnecessarily restrictive"
- "Ensure the posting is welcoming to career changers and non-traditional backgrounds"

#### Step 5: Enhance Specific Sections

Request improvements:
- "Make the 'What We Offer' section more specific and compelling"
- "Add details about the team structure and who they'll work with"
- "Expand on the company's approach to remote work culture"

### 🎯 Success Criteria

- [ ] All required sections included (header, overview, responsibilities, etc.)
- [ ] Language is gender-neutral and inclusive
- [ ] Clear distinction between required and preferred qualifications
- [ ] Realistic, specific responsibilities (not generic buzzwords)
- [ ] Company values are reflected in the posting
- [ ] Proper markdown formatting with clear headings
- [ ] Compelling without being misleading

### 💡 Key Takeaways

- Instruction files help ensure legal compliance automatically
- Inclusive language requires active attention - Copilot can help identify issues
- Specificity makes postings more attractive than generic descriptions
- Balance between being welcoming and maintaining standards

---

## Best Practices and Tips

### 1. Writing Effective Prompts for Copilot

**Be Specific:**
- ❌ "Create an ADR about databases"
- ✅ "Create an ADR for choosing PostgreSQL over MongoDB for our e-commerce application, focusing on ACID compliance requirements and relational data modeling benefits"

**Provide Context:**
- Include relevant background information
- Mention specific technologies, team sizes, or business constraints
- Reference similar documents if helpful

**Iterate and Refine:**
- Start with a basic generation
- Ask for specific improvements to sections
- Request different tones or perspectives

### 2. Leveraging Instruction Files Effectively

**Review Before Creating:**
- Always read the relevant instruction file first
- Understand the required structure and sections
- Note any organization-specific terminology

**Trust the System:**
- Instruction files are already loaded into Copilot's context
- You don't need to repeat requirements in your prompts
- Focus on the unique content details

**Customize Instructions:**
- Instruction files are living documents
- Update them when standards change
- Add organization-specific guidelines

### 3. Maintaining Consistency

**File Naming:**
- Follow established patterns
- Use lowercase and hyphens
- Be descriptive but concise

**Structure:**
- Let instruction files guide the structure
- Review existing documents as templates
- Maintain section order consistency

**Tone:**
- Different document types require different tones
- ADRs: Technical and objective
- Performance Reviews: Professional and constructive
- Job Postings: Welcoming and authentic

### 4. Quality Assurance

**Always Review Generated Content:**
- Copilot accelerates creation but doesn't replace human judgment
- Check for accuracy and appropriateness
- Verify examples and details make sense

**Test Your Prompts:**
- If results aren't great, refine your prompt
- Add more context or constraints
- Break complex requests into smaller steps

**Learn from Examples:**
- Review existing documents in the repository
- Understand what makes them effective
- Use them to calibrate your prompts

---

## Troubleshooting

### Copilot Not Following Instructions

**Symptom:** Generated content doesn't match the structure in instruction files.

**Solutions:**
1. Ensure you've created the file in the correct directory that matches the `applyTo` pattern
2. Reload VS Code to ensure instruction files are loaded
3. Explicitly reference the instructions: "Following the ADR format guidelines, create..."
4. Check if instruction files have syntax errors

### Content Is Too Generic

**Symptom:** Generated document lacks specific details or uses placeholder text.

**Solutions:**
1. Provide more context in your prompt
2. Include specific examples, technologies, or scenarios
3. Ask Copilot to expand specific sections with more detail
4. Reference concrete examples: "Similar to ADR-001, but for..."

### Inconsistent Formatting

**Symptom:** Markdown formatting doesn't match existing documents.

**Solutions:**
1. Ask Copilot to review formatting: "Ensure this follows standard markdown formatting"
2. Compare with existing documents and ask for consistency
3. Be explicit about formatting needs: "Use bullet points for responsibilities"

### Missing Required Sections

**Symptom:** Generated document is missing sections required by instructions.

**Solutions:**
1. Ask directly: "Add the missing Consequences section to this ADR"
2. Reference the instructions: "Ensure all required sections from the performance review guidelines are included"
3. Generate in stages: "First create the outline, then fill in each section"

### Tone Is Inappropriate

**Symptom:** Content is too casual, too formal, or doesn't match the document type.

**Solutions:**
1. Be explicit about tone: "Use a professional but warm tone"
2. Ask for adjustments: "Make this more constructive and less critical"
3. Reference examples: "Match the tone of the existing performance reviews"

---

## Advanced Techniques

### Chaining Requests

For complex documents, break the task into steps:

1. "Create an outline for this ADR with all required sections"
2. "Expand the Context section with more background"
3. "Add three alternatives considered"
4. "Complete the Consequences section with both positive and negative impacts"

### Using Copilot for Review

Copilot can help review documents you or others have written:

- "Review this job posting for inclusive language"
- "Check if this ADR includes all required sections"
- "Suggest improvements to make this performance review more specific"
- "Identify any vague or unclear statements in this document"

### Cross-Document Consistency

Ensure consistency across related documents:

- "Review all ADRs and ensure this new one follows the same structure"
- "Check that this job posting uses the same company values as others"
- "Ensure the official review aligns with both the self-review and manager notes"

### Updating Instruction Files

As your organization's needs evolve:

1. Identify patterns in manual corrections you make
2. Update instruction files with new guidelines
3. Test with Copilot to ensure instructions are clear
4. Share updates with the team

---

## Next Steps

### Explore Further

1. **Create Additional Documents:**
   - Create ADR-004 for another technical decision
   - Write performance reviews for Bob and Jimmy
   - Draft more job postings for different roles

2. **Customize Instruction Files:**
   - Add organization-specific requirements
   - Include company-specific terminology
   - Add examples of excellent documents

3. **Share Knowledge:**
   - Train your team on using instruction files
   - Document your team's best practices
   - Create instruction files for other document types

### Apply to Your Projects

1. **Identify Documentation Needs:**
   - What types of documents does your team create regularly?
   - What standards or formats do they need to follow?

2. **Create Instruction Files:**
   - Start with one document type
   - Use this workshop's instruction files as templates
   - Test and refine with Copilot

3. **Build a Documentation System:**
   - Create a repository structure
   - Add instruction files
   - Establish review processes
   - Train team members

---

## Additional Resources

### GitHub Copilot Documentation
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [Copilot Chat in VS Code](https://code.visualstudio.com/docs/copilot/copilot-chat)

### Documentation Best Practices
- [Architectural Decision Records (ADRs)](https://adr.github.io/)
- [Writing Inclusive Job Postings](https://www.linkedin.com/business/talent/blog/talent-acquisition/how-to-write-inclusive-job-descriptions)

### Repository Examples
- Review the existing documents in this repository
- [architectual-decision-records/](architectual-decision-records/)
- [annual-reviews/](annual-reviews/)
- [job-postings/](job-postings/)

---

## Feedback and Contributions

This workshop is a living document. If you have suggestions for improvements:

1. Try the exercises and note any issues
2. Identify sections that need clarification
3. Suggest additional examples or scenarios
4. Share your own best practices

---

## Conclusion

You've now learned how to leverage GitHub Copilot with instruction files to create professional documentation efficiently and consistently. The key principles are:

✅ **Structure:** Instruction files provide consistent frameworks  
✅ **Quality:** Built-in best practices ensure high-quality output  
✅ **Efficiency:** AI assistance speeds up creation while maintaining standards  
✅ **Scalability:** Once set up, the system works for the entire team  

Remember: Copilot is a tool that amplifies your expertise, not a replacement for it. The combination of clear instructions, thoughtful prompts, and human judgment creates the best results.

Happy documenting! 🚀
