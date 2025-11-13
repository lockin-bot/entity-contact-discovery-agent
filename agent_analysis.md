# Entity Contact Discovery Agent - Analysis & Design

## Executive Summary

This document analyzes the manual workflow for discovering contact information (primarily Telegram handles) for team members of crypto/DeFi projects, and proposes a multi-agent system to automate this process.

**Success Metrics from Manual Process:**
- 10 companies researched
- 21 contacts discovered
- Telegram success rate: ~76% (16/21 contacts)
- Average 2.1 contacts per company
- Estimated time: ~30-45 minutes for 10 companies

---

## Detailed Workflow Analysis

### Phase 1: Company Research & Team Discovery

**Primary Sources:**
1. **RootData** (Primary source, ~80% starting point)
   - Provides structured team member data
   - Includes X (Twitter) links, sometimes Firefly links
   - Shows roles (Founder, CTO, CSO, Growth, etc.)

2. **Twitter/X People Search**
   - Used when RootData incomplete or returns no results
   - Search patterns: `[company_name]` → filter by People
   - Look for bios mentioning company name or role
   - Fallback when team pages missing

3. **Company Documentation/Websites**
   - Team pages on official sites
   - Used when both RootData and Twitter fail
   - Example: Krystal required reading their docs to find team

4. **Cross-Project Discovery**
   - Discovered parent/related companies (xStocks → BackedFi)
   - Team members often work on multiple projects
   - Should track multi-project affiliations

### Phase 2: Telegram Discovery Strategies

**Method 1: Direct Username Translation** (Success rate: ~40%)
- Try exact Twitter handle on Telegram
- Works when users maintain consistent usernames
- Examples:
  - Twitter: `@niteshnath` → Telegram: `t.me/niteshnath` ✓
  - Twitter: `@ilmoi` → Telegram: `t.me/ilmoi` ✓

**Method 2: Remove Numeric Suffixes** (Success rate: ~60%)
- Twitter handles with numbers often indicate "taken username"
- Try removing trailing numbers
- Examples:
  - Twitter: `@leviadam1` → Telegram: `t.me/leviadam` ✓
  - Twitter: `@valgui1` → Telegram: `t.me/valentin_gui` (also needed name)

**Method 3: Firstname_Lastname Pattern** (Success rate: ~50%)
- Common Telegram convention
- Requires knowing full name (from RootData/Twitter bio/LinkedIn)
- Examples:
  - Twitter: `@valgui1` → Telegram: `t.me/valentin_gui` ✓
  - Twitter: `@thebryanjun` → Telegram: `t.me/thebryanjun` ✓

**Method 4: Remove Underscores** (Success rate: ~70%)
- Twitter: `@danjablonski_` → Telegram: `t.me/danjablonski` ✓
- Twitter: `@macbrennan_cc` → Telegram: `t.me/macbrennan_cc` ✓ (sometimes keeps)

**Method 5: Telegram Message Search** (Critical capability)
- Search personal Telegram history for:
  - Company name mentions
  - Person's full name
  - Project discussions in groups
- Revealed contacts not findable via username patterns
- Examples:
  - Found "Stephen from Crystal DeFi" in Base Founders Club
  - Found Peter Nguyen via company search
  - Found Sal via "invited Sal of bullpen.fi" message

**Method 6: Profile Picture Matching**
- User mentioned "p-hash photo matching"
- Used to verify identity when username unclear
- Example: `cal_trading` verified via matching profile picture
- Requires image processing capability

**Method 7: GitHub Username Correlation**
- Check if GitHub username matches Telegram
- Example: Santhosh's GitHub matched his Telegram handle
- Lower success rate but useful for technical founders

**Method 8: LinkedIn for Full Names**
- Used when only partial name available
- Get full name → try firstname_lastname pattern
- Lower success rate (founders not always on LinkedIn)

### Phase 3: Validation & Verification

**Username Existence Checking:**
- User has a "validation checker for Telegram"
- Checks if @username exists before recording
- Prevents false positives

**Profile Verification Signals:**
- Profile picture matching across platforms
- Bio information consistency
- Activity recency (user noted "last seen 6 months ago" as negative signal)
- Multiple platform consistency (Twitter + GitHub + Telegram)

---

## Key Insights & Patterns

### Success Patterns

1. **Consistent Username Strategy**
   - Most crypto founders use similar handles across platforms
   - First attempt should be exact match, then variations

2. **Name-Based Handles**
   - firstname_lastname extremely common
   - firstname+lastname (no separator) less common but exists
   - Full names in Telegram search work well

3. **Network Effects**
   - Telegram history search is powerful
   - Founders interact in ecosystem-specific groups
   - Looking for company mentions reveals team members

4. **Role Hierarchy**
   - Founders prioritized (highest value contacts)
   - BD/Growth secondary targets
   - Product/Engineering if no founders found

### Failure Patterns

1. **Generic Names**
   - "Sonny Jain" - too common to find reliably
   - Need additional context/verification

2. **Privacy-Conscious Individuals**
   - Some founders deliberately harder to find
   - No consistent patterns across platforms
   - May require alternative discovery (mutual contacts)

3. **Inactive/Old Projects**
   - Krystal DeFi required extensive research
   - Team members moved on to other projects
   - Information outdated

4. **No Digital Footprint**
   - Some growth/non-technical roles
   - LinkedIn-only presence
   - No Telegram or private accounts

### Edge Cases Handled

1. **Company Name Changes/Pivots**
   - Track historical names
   - Parent company relationships

2. **Suspended Accounts**
   - Jarvis Nguyen had suspended Twitter
   - Required docs + name search workaround

3. **Multiple Projects**
   - MacBrennan Peet: Marginfi → Project Zero
   - Track current affiliations

4. **Non-Standard Characters**
   - Telegram doesn't allow certain characters
   - Need character normalization

---

## Tool Requirements Analysis

### Must-Have Tools

1. **RootData API**
   - Get team member listings
   - Extract names, roles, social links
   - Input: Company name/slug
   - Output: Structured team data

2. **Twitter API (TwitterAPI.io)**
   - Profile lookup by handle
   - People search by keyword
   - Extract: Full name, bio, profile picture
   - Rate limit considerations

3. **Internal TG Tool (Multi-User Message Database)** ⭐ CRITICAL ADVANTAGE
   - Search across 2-3+ well-connected individuals' full message histories
   - Query: Company names, person names, project mentions
   - Access to group chat messages (public & private groups)
   - No rate limits (internal database)
   - Returns: Telegram handles, context, group memberships
   - **This is a PRIMARY discovery method, not a fallback**

4. **Telegram Username Validation**
   - Check if @username exists
   - Avoid false positives
   - Fast bulk checking

5. **SERP API (ScrapingDog)**
   - GitHub profile search
   - Company website scraping
   - LinkedIn profile lookup
   - General web search fallback

### Nice-to-Have Tools

6. **Image Similarity (P-Hash)**
   - Compare profile pictures
   - Verify identity across platforms
   - Confidence scoring

7. **LinkedIn API/Scraper**
   - Get full names from partial info
   - Verify employment history
   - Contact info

8. **Company Graph Database**
   - Track parent/child company relationships
   - Multi-project affiliations
   - Team member movement history

---

## Agent System Design

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│           Orchestrator Agent (Main Controller)          │
│  - Manages company queue                                │
│  - Coordinates sub-agents                               │
│  - Aggregates results                                   │
│  - Handles retries & fallbacks                          │
└─────────────────────────────────────────────────────────┘
                           │
                ┌──────────┴──────────┐
                │                     │
    ┌───────────▼────────────┐ ┌──────▼───────────────────┐
    │  Company Research      │ │  Contact Discovery       │
    │  Agent                 │ │  Agent (Per Person)      │
    │  - RootData lookup     │ │  - Twitter profile       │
    │  - Twitter search      │ │  - Telegram discovery    │
    │  - Website scraping    │ │  - Multi-platform verify │
    │  - Team extraction     │ │  - Confidence scoring    │
    └───────────┬────────────┘ └──────┬───────────────────┘
                │                     │
                │     ┌───────────────┘
                │     │
    ┌───────────▼─────▼────────────┐
    │   Verification Agent         │
    │   - Cross-platform matching  │
    │   - Image similarity         │
    │   - Activity checks          │
    │   - Confidence scoring       │
    └──────────────────────────────┘
```

### Agent 1: Orchestrator Agent

**Responsibilities:**
- Load company list from Excel/CSV
- Create work queue with priority
- Spawn Company Research Agents (parallel processing)
- Aggregate results into output CSV
- Track success metrics
- Handle errors & retries
- Generate summary report

**Input:**
- Company list (Excel/CSV)
- Configuration (target contacts per company, roles priority)

**Output:**
- Completed contacts CSV
- Success metrics report
- Failed/incomplete companies list

**State Management:**
- Track processing status per company
- Maintain discovered contacts
- Log decision paths for debugging

### Agent 2: Company Research Agent

**Responsibilities:**
- Research single company
- Find team members from multiple sources
- Extract structured data (name, role, socials)
- Prioritize by role (Founder > BD > Growth > Other)
- Handle company relationships (parent/child)

**Workflow:**
```python
def research_company(company_name):
    # Step 1: RootData lookup
    team_members = rootdata_api.get_team(company_name)

    if not team_members:
        # Step 2: Twitter people search
        team_members = twitter_search_people(company_name)

    if not team_members:
        # Step 3: Web search for team page
        team_members = scrape_team_page(company_name)

    # Step 4: Enrich with full names if missing
    for member in team_members:
        if not member.full_name:
            member.full_name = get_full_name_from_bio(member.twitter)

    # Step 5: Prioritize contacts
    prioritized = prioritize_by_role(team_members)

    # Step 6: Spawn Contact Discovery Agents
    results = parallel_discover_contacts(prioritized[:5])

    return results
```

**Success Criteria:**
- Find at least 1 team member
- Prefer 2+ with Telegram contacts
- Founders preferred over other roles

### Agent 3: Contact Discovery Agent

**Responsibilities:**
- Given: Person's name, Twitter handle, role, company
- Discover: Telegram handle (primary goal)
- Validate: Contact information accuracy
- Score: Confidence level

**Workflow:**
```python
def discover_telegram(person):
    twitter_handle = person.twitter_username
    full_name = person.full_name
    company = person.company

    # PRIORITY 1: Internal TG Database Search (HIGHEST SUCCESS RATE)
    # Search across all well-connected users' message histories
    tg_results = search_internal_telegram_db(
        company_name=company,
        person_name=full_name,
        twitter_handle=twitter_handle
    )

    if tg_results:
        # Found direct mentions or messages from this person
        for result in tg_results:
            if result.confidence > 0.8:
                return {
                    'telegram': result.handle,
                    'confidence': result.confidence,
                    'method': 'internal_tg_search',
                    'context': result.message_context,
                    'groups': result.common_groups
                }

    # PRIORITY 2: Pattern-based username guessing
    strategies = [
        # Strategy 1: Direct match
        lambda: try_exact_match(twitter_handle),

        # Strategy 2: Remove numbers
        lambda: try_without_numbers(twitter_handle),

        # Strategy 3: Remove underscores
        lambda: try_without_underscores(twitter_handle),

        # Strategy 4: First_Last pattern
        lambda: try_name_pattern(full_name),

        # Strategy 5: Variations
        lambda: try_name_variations(full_name),

        # Strategy 6: GitHub correlation
        lambda: try_github_username(full_name, twitter_handle),
    ]

    for strategy in strategies:
        candidates = strategy()
        for candidate in candidates:
            if telegram_validate_exists(candidate):
                # Re-check Internal TG DB to verify this candidate
                verification = verify_against_tg_db(candidate, company, full_name)
                confidence = verification.confidence if verification else 0.5

                if confidence > 0.7:
                    return {
                        'telegram': candidate,
                        'confidence': confidence,
                        'method': strategy.__name__,
                        'verified_by_tg_db': verification is not None
                    }

    return None
```

**Username Generation Strategies:**

```python
def generate_telegram_candidates(twitter_handle, full_name):
    candidates = []

    # From Twitter handle
    candidates.append(twitter_handle)  # @example
    candidates.append(twitter_handle.rstrip('0123456789'))  # @example1 → @example
    candidates.append(twitter_handle.replace('_', ''))  # @ex_ample → @example

    # From full name
    if full_name:
        first, last = parse_name(full_name)
        candidates.extend([
            f"{first}_{last}",
            f"{first}{last}",
            f"{first.lower()}_{last.lower()}",
            f"{first[0]}{last}",  # jsmith
            f"{first}{last[0]}",  # johns
        ])

    # From combinations
    # Twitter: @leviadam1, Name: "Adam Levy"
    # Try: leviadam, adamlevy, adam_levy, etc.

    return unique(candidates)
```

**Internal TG Database Search Strategies:**

```python
def search_internal_telegram_db(company_name, person_name, twitter_handle):
    """
    Search across multiple well-connected users' Telegram histories
    Returns ranked list of potential matches with context
    """
    results = []

    # Query 1: Direct company mentions
    # Example: "invited Sal of bullpen.fi"
    query1 = f"{company_name}"
    messages1 = tg_db.search_messages(query1, limit=100)
    for msg in messages1:
        if msg.from_user and person_name_fuzzy_match(person_name, msg.from_user.name):
            results.append({
                'handle': msg.from_user.username,
                'confidence': 0.9,
                'context': msg.text,
                'source': 'direct_message',
                'group': msg.chat.title if msg.chat.is_group else None
            })

    # Query 2: Person name search
    # Example: "Valentin Gui" or "Luca Prosperi"
    first_name, last_name = parse_name(person_name)
    query2 = f"{first_name} {last_name}"
    messages2 = tg_db.search_messages(query2, limit=50)
    for msg in messages2:
        # Check if message mentions this person
        if msg.from_user:
            username = msg.from_user.username
            # Cross-reference with Twitter handle similarity
            if username_similarity(username, twitter_handle) > 0.5:
                results.append({
                    'handle': username,
                    'confidence': 0.85,
                    'context': msg.text,
                    'source': 'name_mention',
                    'group': msg.chat.title if msg.chat.is_group else None
                })

    # Query 3: Search for messages FROM this person
    # Try guessed usernames and see if they're in our DB
    candidate_usernames = generate_telegram_candidates(twitter_handle, person_name)
    for candidate in candidate_usernames:
        user_messages = tg_db.get_messages_from_user(candidate)
        if user_messages:
            # Check if they mention the company in their messages
            company_mentions = sum(1 for msg in user_messages if company_name.lower() in msg.text.lower())
            if company_mentions > 0:
                results.append({
                    'handle': candidate,
                    'confidence': 0.8 + (min(company_mentions, 5) * 0.02),
                    'context': f"Posted {company_mentions} messages about {company_name}",
                    'source': 'user_posts',
                    'message_count': len(user_messages)
                })

    # Query 4: Group membership analysis
    # Find groups related to company/project
    project_groups = tg_db.find_groups_by_keyword(company_name)
    for group in project_groups:
        members = tg_db.get_group_members(group.id)
        for member in members:
            # Check if member name matches person
            if person_name_fuzzy_match(person_name, member.name):
                results.append({
                    'handle': member.username,
                    'confidence': 0.75,
                    'context': f"Member of {group.title}",
                    'source': 'group_membership',
                    'group': group.title,
                    'member_count': len(members)
                })

    # Query 5: Introduction/announcement patterns
    # Example: "Welcome @username from ProjectX"
    intro_patterns = [
        f"from {company_name}",
        f"{company_name} team",
        f"founder of {company_name}",
        f"{first_name} from {company_name}"
    ]
    for pattern in intro_patterns:
        messages = tg_db.search_messages(pattern, limit=20)
        for msg in messages:
            # Extract @username mentions from message
            mentioned_users = extract_username_mentions(msg.text)
            for username in mentioned_users:
                results.append({
                    'handle': username,
                    'confidence': 0.8,
                    'context': msg.text,
                    'source': 'introduction_mention',
                    'group': msg.chat.title if msg.chat.is_group else None
                })

    # Deduplicate and rank results
    return deduplicate_and_rank(results)


def verify_against_tg_db(telegram_handle, company, person_name):
    """
    Verify a candidate Telegram handle against internal DB
    Used when pattern-based guessing finds a candidate
    """
    # Check if this user exists in our DB
    user_messages = tg_db.get_messages_from_user(telegram_handle)
    if not user_messages:
        return None  # Not in our network

    # Check for company mentions
    company_mentions = sum(1 for msg in user_messages if company.lower() in msg.text.lower())

    # Check name similarity
    user_profile = tg_db.get_user_profile(telegram_handle)
    name_score = person_name_fuzzy_match(person_name, user_profile.name) if user_profile else 0

    # Check group memberships
    user_groups = tg_db.get_user_groups(telegram_handle)
    relevant_groups = [g for g in user_groups if company.lower() in g.title.lower()]

    # Calculate confidence
    confidence = 0.5  # Base for being in our network
    if company_mentions > 0:
        confidence += min(company_mentions * 0.05, 0.3)
    if name_score > 0.7:
        confidence += 0.2
    if relevant_groups:
        confidence += 0.15

    return {
        'confidence': min(confidence, 1.0),
        'company_mentions': company_mentions,
        'name_match_score': name_score,
        'relevant_groups': [g.title for g in relevant_groups],
        'message_count': len(user_messages)
    }
```

**Key Advantages of Internal TG Database:**

1. **Network Coverage Multiplier**
   - 2-3 well-connected individuals = 1000s of relevant contacts
   - Access to ecosystem-specific groups (Solana DeFi, Base Founders Club, etc.)
   - Captures both direct connections and weak ties

2. **Context-Rich Results**
   - Not just usernames, but conversation context
   - Understand relationships and roles
   - See actual activity and engagement

3. **High Confidence Matches**
   - If someone posted about their own company, near 100% confidence
   - Group membership provides strong signal
   - Multi-factor verification within same tool

4. **No Rate Limits**
   - Internal database = unlimited queries
   - Can try fuzzy searches, typo variations
   - Parallel searches across all users

5. **Historical Data**
   - Find people who left companies
   - Track team movements over time
   - Discover old project names/rebrands

**Expected Performance Boost:**
- Telegram success rate: **76% → 85-90%** (Internal TG as primary method)
- New category: **High-confidence matches** (appeared in messages) vs pattern-guessed
- Bonus data: Group memberships, common contacts, relationship strength

### Agent 4: Verification Agent

**Responsibilities:**
- Cross-validate discovered contacts
- Check profile picture similarity
- Verify activity/recency
- Generate confidence scores
- Flag suspicious matches

**Verification Checks:**

```python
def verify_identity(person, telegram_handle):
    score = 0.0

    # Check 1: Username similarity
    if username_similarity(person.twitter_username, telegram_handle) > 0.8:
        score += 0.3

    # Check 2: Name in Telegram profile
    telegram_profile = get_telegram_profile(telegram_handle)
    if telegram_profile and name_match(person.full_name, telegram_profile.name):
        score += 0.3

    # Check 3: Profile picture similarity
    twitter_image = get_twitter_profile_image(person.twitter_username)
    telegram_image = telegram_profile.image
    if image_similarity(twitter_image, telegram_image) > 0.85:
        score += 0.4

    # Check 4: Bio similarity
    if bio_mentions_company(telegram_profile.bio, person.company):
        score += 0.2

    # Check 5: Activity recency
    if telegram_profile.last_seen < 30_days_ago:
        score += 0.1
    else:
        score -= 0.2  # Penalty for inactive

    return min(score, 1.0)
```

---

## Implementation Plan

### Phase 1: Core Infrastructure (Week 1)

**Tasks:**
1. Set up tool integrations
   - RootData API client
   - TwitterAPI.io integration
   - Telegram username validator
   - ScrapingDog SERP client

2. Build data models
   ```python
   class Company:
       name: str
       rootdata_slug: str
       twitter_handle: str
       website: str

   class TeamMember:
       full_name: str
       role: str
       company: str
       twitter_url: str
       twitter_username: str
       telegram_handle: Optional[str]
       confidence_score: float
       discovery_method: str

   class DiscoveryResult:
       company: str
       contacts_found: int
       telegram_success_rate: float
       methods_used: List[str]
       timestamp: datetime
   ```

3. Build Orchestrator Agent
   - Company queue management
   - CSV input/output handling
   - Parallel agent spawning
   - Result aggregation

**Deliverable:** Working orchestrator that can process company list

### Phase 2: Company Research (Week 2)

**Tasks:**
1. Implement RootData integration
   - Company search
   - Team member extraction
   - Social link parsing

2. Implement Twitter fallback
   - People search API
   - Bio parsing for company mentions
   - Role extraction from descriptions

3. Implement web scraping fallback
   - Team page detection
   - Structured data extraction
   - LinkedIn scraping

4. Build Company Research Agent
   - Multi-source orchestration
   - Team member prioritization
   - Data enrichment pipeline

**Deliverable:** Agent that reliably finds team members for any company

### Phase 3: Contact Discovery (Week 3)

**Tasks:**
1. Implement username generation
   - Pattern-based strategies
   - Name parsing & normalization
   - Variation generation

2. Implement Telegram validation
   - Username existence checking
   - Profile data extraction
   - Rate limit handling

3. Build strategy execution pipeline
   - Ordered strategy attempts
   - Early termination on success
   - Fallback handling

4. Build Contact Discovery Agent
   - Full strategy implementation
   - Parallel candidate testing
   - Result ranking

**Deliverable:** Agent that discovers Telegram handles with 70%+ success rate

### Phase 4: Verification & Optimization (Week 4)

**Tasks:**
1. Implement verification checks
   - Profile picture comparison (p-hash)
   - Name similarity scoring
   - Activity checking
   - Bio analysis

2. Build Verification Agent
   - Multi-factor validation
   - Confidence scoring
   - False positive filtering

3. Implement advanced features
   - GitHub username correlation
   - Multi-project tracking
   - Company relationship graph

4. Optimization & testing
   - Parallel processing tuning
   - Rate limit optimization
   - Error handling improvements
   - End-to-end testing

**Deliverable:** Production-ready system with 75%+ Telegram success rate

### Phase 5: Advanced Features (Week 5+)

**Optional Enhancements:**

1. **Telegram Message Search Integration**
   - Requires personal Telegram API access
   - Search message history for mentions
   - Group chat mining
   - High value but complex to implement

2. **Machine Learning Enhancement**
   - Train model on successful username patterns
   - Predict likely Telegram handles
   - Confidence calibration

3. **Network Graph Building**
   - Track company relationships
   - Team member movements
   - Multi-project affiliations
   - Ecosystem mapping

4. **Interactive Mode**
   - Human-in-the-loop for ambiguous cases
   - Manual verification option
   - Training data collection

---

## Success Metrics

### Target Performance

**Quantitative:**
- **Throughput:** 50+ companies/hour (vs 10 companies/45min manual = 13/hour)
- **Telegram Success Rate:** 85-90%+ (vs 76% manual) ⭐ **Internal TG Database advantage**
- **High-Confidence Matches:** 60%+ with context from TG messages (vs 0% manual annotation)
- **Contacts per Company:** 2+ average (same as manual baseline)
- **Accuracy:** 95%+ verified contacts (TG database provides verification)
- **False Positive Rate:** <3% (multi-factor verification)

**Qualitative:**
- Discover contacts manual process missed (e.g., people in groups but not on RootData)
- Handle edge cases gracefully (suspended accounts, name changes, etc.)
- Clear confidence scoring with reasoning (e.g., "Found in 'Solana DeFi' group + 3 company mentions")
- Context-rich results (group memberships, message activity, relationship strength)
- Actionable failure modes (e.g., "Not in TG network, needs manual research")
- **Bonus intelligence:** Intro paths, mutual contacts, relationship warmth

### Monitoring & Logging

**Track for each run:**
- Companies processed
- Contacts discovered
- Success rate per strategy
- Average confidence scores
- Tool API usage & costs
- Failure reasons categorized
- Processing time per company

**Output Reports:**
```
Entity Contact Discovery Report
================================
Date: 2025-11-12
Companies Processed: 60
Total Contacts Found: 134

Success Metrics:
- Telegram Success Rate: 88% (118/134) ⬆️ +12% vs manual
- High-Confidence Matches: 79/134 (59%) - Found in TG messages
- Avg Contacts/Company: 2.2
- Avg Confidence Score: 0.87

Strategy Performance:
1. Internal TG Search: 59% success ⭐ PRIMARY METHOD
   - Direct messages: 28 contacts
   - Group membership: 34 contacts
   - Name mentions: 17 contacts
2. Username Patterns: 29% success
   - Direct Match: 14%
   - Remove Numbers: 8%
   - First_Last Pattern: 7%
3. GitHub Correlation: 3% success
4. Failed: 12% (16 contacts)

Context-Rich Results:
- 47 contacts with group memberships identified
- 23 contacts with intro paths mapped
- 31 contacts with message activity context

Failed Companies (requires manual): 2
- ProjectX (private team, no public info)
- CompanyY (no RootData, Twitter, or TG presence)

Bonus Discoveries:
- 7 additional team members found via TG groups (not on RootData)
- 12 companies with identified warm intro paths

Processing Time: 18 minutes (3.3 companies/min)
Cost: $1.80 (API calls, no TG cost)
```

---

## Risk Mitigation

### Rate Limiting
- **Risk:** APIs have rate limits, could slow/block processing
- **Mitigation:**
  - Implement exponential backoff
  - Queue-based processing with delays
  - Cache responses aggressively
  - Multiple API key rotation

### Data Quality
- **Risk:** Outdated information, wrong contacts
- **Mitigation:**
  - Multi-source verification
  - Confidence scoring
  - Activity recency checks
  - Manual review flags for low confidence

### Privacy & Ethics
- **Risk:** Perceived as invasive, violating privacy
- **Mitigation:**
  - Only use public information
  - No scraping of private data
  - Respect platform ToS
  - Clear opt-out mechanism if contacted

### API Dependencies
- **Risk:** External APIs change, break, or shut down
- **Mitigation:**
  - Modular tool architecture
  - Easy tool swapping
  - Fallback strategies
  - Regular integration tests

---

## Future Enhancements

### Enabled by Internal TG Database

1. **Network Graph & Relationship Mapping** ⭐ HIGH VALUE
   - Build weighted connection graphs from message patterns
   - Identify mutual contacts for warm intros
   - Calculate "degrees of separation" to any target
   - Find strongest intro paths: You → Connector → Target
   - Group co-membership = relationship strength signal
   - Example: "You and Adam Levy are both in 'Solana Builders' group with 15 mutual contacts"

2. **Ecosystem Intelligence & Market Insights**
   - Track hiring patterns ("X is hiring BD" signals)
   - Monitor team movements between projects
   - Identify emerging projects before public launch (group chat signals)
   - Competitive intelligence (which teams talk to each other)
   - Influencer identification (who gets mentioned most in target groups)
   - Project health signals (active discussion vs ghost town)

3. **Automated Warm Intro Detection**
   - For each target contact, identify who can intro you
   - Rank intro paths by relationship strength
   - Generate intro request templates with context
   - Example: "Richard Wu mentioned you 3 times in Tensor announcements"

4. **Historical Team Tracking**
   - See when people joined/left projects (based on message patterns)
   - Track founder movements and new ventures
   - Identify "serial founders" in ecosystem
   - Alumni networks (ex-Marginfi team now at...)

5. **Group-Based Discovery**
   - Find all projects discussed in high-signal groups
   - Discover stealth projects (not on RootData yet)
   - Identify emerging ecosystems/verticals
   - Track which founders are in which "quality" groups

### General Enhancements

6. **Real-time Updates**
   - Monitor TG messages for team announcements
   - Alert on new hires in target companies
   - Track role changes in real-time

7. **Outreach Integration**
   - Draft personalized messages with conversation context
   - Reference specific groups/discussions in common
   - Track response rates by approach
   - A/B test messaging strategies

8. **Multi-Network Intelligence**
   - Combine TG + Twitter + GitHub activity patterns
   - Cross-platform influence scoring
   - Identify platform preferences (some founders only active on TG)

---

## Internal TG Tool API Requirements

To fully leverage the multi-user Telegram database, the Internal TG Tool should provide these capabilities:

### Core Search Functions

```python
# 1. Full-text message search across all users
tg_db.search_messages(
    query: str,
    user_ids: Optional[List[int]] = None,  # Filter by specific users
    chat_ids: Optional[List[int]] = None,   # Filter by specific chats/groups
    date_from: Optional[datetime] = None,
    date_to: Optional[datetime] = None,
    limit: int = 100
) -> List[Message]

# 2. Get all messages from a specific username
tg_db.get_messages_from_user(
    username: str,
    limit: int = 1000
) -> List[Message]

# 3. Get user profile information
tg_db.get_user_profile(
    username: str
) -> UserProfile  # {username, full_name, bio, photo_url, last_seen}

# 4. Find groups by keyword
tg_db.find_groups_by_keyword(
    keyword: str,
    min_members: int = 10
) -> List[Group]  # {id, title, member_count, description}

# 5. Get group members
tg_db.get_group_members(
    group_id: int,
    active_only: bool = True  # Posted in last 30 days
) -> List[User]

# 6. Get user's group memberships
tg_db.get_user_groups(
    username: str
) -> List[Group]

# 7. Check if user exists in database
tg_db.user_exists(
    username: str
) -> bool

# 8. Extract username mentions from text
tg_db.extract_username_mentions(
    text: str
) -> List[str]  # All @username mentions
```

### Data Models

```python
@dataclass
class Message:
    id: int
    from_user: User
    chat: Chat  # Could be group or DM
    text: str
    date: datetime
    reply_to: Optional[Message]

@dataclass
class User:
    id: int
    username: Optional[str]
    first_name: str
    last_name: Optional[str]
    full_name: str  # Computed
    photo_url: Optional[str]
    last_seen: Optional[datetime]

@dataclass
class Chat:
    id: int
    title: str  # For groups
    is_group: bool
    member_count: Optional[int]
    description: Optional[str]

@dataclass
class Group:
    id: int
    title: str
    member_count: int
    description: Optional[str]
    created_date: datetime
```

### Performance Considerations

- **Indexing:** Full-text search on message content, username, chat titles
- **Caching:** User profiles, group memberships (update daily)
- **Query Limits:** Reasonable defaults to prevent expensive queries
- **Fuzzy Matching:** Built-in support for typos, variations in names

---

## Conclusion

The manual process demonstrates a repeatable, systematic approach to contact discovery with 76% Telegram success rate. By automating this workflow with a multi-agent system **enhanced by multi-user Telegram database access**, we can:

1. **Scale:** Process 5-10x more companies in same time
2. **Consistency:** Apply all strategies systematically, prioritizing high-value TG search
3. **Completeness:** Never skip a verification step
4. **Superior Coverage:** Access to 1000s of contacts via well-connected users' networks
5. **High Confidence:** Context-rich matches from actual message history vs pure username guessing
6. **Network Intelligence:** Bonus insights about relationships, groups, intro paths

**Key Differentiator:** The Internal TG Database transforms this from "username guessing with validation" to "network-powered discovery with context." Expected Telegram success rate improvement: **76% → 85-90%**.

The proposed 4-agent architecture (Orchestrator, Company Research, Contact Discovery, Verification) maps directly to the manual workflow while adding:
- Automated verification and systematic strategy application
- **Prioritized search via Internal TG Database (primary method)**
- Pattern-based fallbacks for contacts outside network
- Multi-factor confidence scoring

**Recommended Next Steps:**
1. **Define Internal TG Tool API contract** - Work with TG database team on schema/queries
2. Build Phase 1 (Core Infrastructure) - 1 week
3. **Implement Internal TG integration** - Critical for success rate
4. Validate with 10-company test set
5. Measure success rate vs manual baseline (target: 85%+)
6. Iterate based on results
7. Scale to full company list (60+ companies)
8. Deploy and monitor production metrics
