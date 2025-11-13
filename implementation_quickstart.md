# Implementation Quick Start Guide

## Immediate Next Steps (Week 1)

### Day 1-2: Internal TG Tool API Design

**Critical First Step:** Define the API contract with your TG database team.

**Action Items:**
1. Share the API requirements section from `agent_analysis.md`
2. Schedule kickoff meeting with TG database team
3. Agree on:
   - Available data scope (users, date ranges, groups)
   - API endpoints and response formats
   - Query performance expectations
   - Authentication/access methods

**Deliverable:** API specification document + test endpoint access

---

### Day 3-4: Project Setup & Tool Stubs

**Goal:** Set up infrastructure and create mock implementations

```bash
# Project structure
EntityContactDiscovery/
├── agents/
│   ├── orchestrator.py       # Main coordinator
│   ├── company_research.py   # Find team members
│   ├── contact_discovery.py  # Find Telegram handles
│   └── verification.py       # Verify matches
├── tools/
│   ├── rootdata.py          # RootData API client
│   ├── twitter.py           # TwitterAPI.io client
│   ├── telegram_internal.py # ⭐ Internal TG database client
│   ├── telegram_validator.py # Username existence check
│   └── scraping.py          # ScrapingDog SERP client
├── models/
│   ├── company.py           # Data models
│   ├── team_member.py
│   └── discovery_result.py
├── utils/
│   ├── name_parsing.py      # Parse names, generate variants
│   ├── username_generation.py
│   └── fuzzy_matching.py    # Name similarity, p-hash
├── config/
│   └── settings.py          # API keys, configs
├── tests/
│   └── test_*.py
└── main.py                   # Entry point
```

**Action Items:**
1. Set up Python project with proper structure
2. Create stub implementations for all tools (return mock data)
3. Define data models (Company, TeamMember, DiscoveryResult)
4. Write basic tests for data model validation

**Deliverable:** Running project skeleton with mock data flowing through

---

### Day 5-7: Core Tool Integrations

**Priority Order:**
1. ⭐ **Internal TG Tool** (highest impact)
2. **RootData API** (primary data source)
3. **Twitter API** (name enrichment)
4. **Telegram Validator** (existence checks)
5. ScrapingDog (fallback, lower priority)

#### 1. Internal TG Tool Integration (Day 5)

**Implementation checklist:**

```python
# tools/telegram_internal.py
class InternalTelegramDB:
    def __init__(self, api_endpoint, auth_token):
        self.api = api_endpoint
        self.auth = auth_token

    def search_messages(self, query: str, limit: int = 100):
        """Search across all users' message histories"""
        # Implement API call
        pass

    def get_messages_from_user(self, username: str, limit: int = 1000):
        """Get all messages from specific username"""
        pass

    def get_user_profile(self, username: str):
        """Get user profile info"""
        pass

    def find_groups_by_keyword(self, keyword: str):
        """Find groups matching keyword"""
        pass

    def get_group_members(self, group_id: int):
        """Get members of a group"""
        pass

    def user_exists(self, username: str) -> bool:
        """Check if username exists in database"""
        pass
```

**Tests to write:**
- Search for known company name, verify results
- Search for known person name, verify match
- Get messages from known username, verify content
- Performance test: Query response time < 2s

#### 2. RootData API Integration (Day 6)

```python
# tools/rootdata.py
class RootDataClient:
    def search_company(self, company_name: str):
        """Search for company by name"""
        pass

    def get_team_members(self, company_slug: str):
        """Get team members for a company"""
        # Returns: List[{name, role, twitter, linkedin, etc}]
        pass

    def get_company_details(self, company_slug: str):
        """Get company info"""
        pass
```

**Tests:**
- Search for "Marginfi", verify team members returned
- Verify social links properly parsed
- Handle companies not found gracefully

#### 3. Twitter API Integration (Day 6-7)

```python
# tools/twitter.py
class TwitterClient:
    def get_profile(self, handle: str):
        """Get profile by handle"""
        # Returns: {username, full_name, bio, profile_image_url}
        pass

    def search_people(self, query: str, limit: int = 20):
        """Search for people by keyword"""
        pass
```

#### 4. Telegram Validator (Day 7)

```python
# tools/telegram_validator.py
class TelegramValidator:
    def username_exists(self, username: str) -> bool:
        """Check if Telegram username exists"""
        pass

    def batch_check(self, usernames: List[str]) -> Dict[str, bool]:
        """Check multiple usernames at once"""
        pass
```

**Deliverable:** All core tools integrated with tests passing

---

## Week 2: Build Contact Discovery Agent

This is the core logic that finds Telegram handles.

### Implementation Steps

#### Step 1: Username Generation

```python
# utils/username_generation.py
def generate_telegram_candidates(twitter_handle: str, full_name: str) -> List[str]:
    """Generate possible Telegram usernames from Twitter + name"""
    candidates = []

    # Twitter-based
    candidates.append(twitter_handle)
    candidates.append(twitter_handle.rstrip('0123456789'))
    candidates.append(twitter_handle.replace('_', ''))

    # Name-based
    if full_name:
        first, last = parse_name(full_name)
        candidates.extend([
            f"{first}_{last}",
            f"{first}{last}",
            f"{first.lower()}_{last.lower()}",
            f"{first[0]}{last}",
        ])

    return list(set(candidates))  # Deduplicate
```

#### Step 2: TG Database Search Strategies

```python
# agents/contact_discovery.py
class ContactDiscoveryAgent:
    def discover_telegram(self, person: TeamMember) -> Optional[DiscoveryResult]:
        """Main discovery logic"""

        # STRATEGY 1: Internal TG Database Search (Primary)
        tg_result = self._search_internal_tg(person)
        if tg_result and tg_result.confidence > 0.8:
            return tg_result

        # STRATEGY 2: Pattern-based username guessing (Fallback)
        pattern_result = self._try_username_patterns(person)
        if pattern_result:
            # Verify against TG database if possible
            verified = self._verify_against_tg_db(
                pattern_result.telegram_handle,
                person
            )
            if verified:
                pattern_result.confidence = verified.confidence
                pattern_result.tg_context = verified.context

            if pattern_result.confidence > 0.7:
                return pattern_result

        return None  # Could not find

    def _search_internal_tg(self, person: TeamMember):
        """Search internal TG database with multiple query types"""
        results = []

        # Query 1: Company name mentions
        company_msgs = self.tg_db.search_messages(person.company)
        for msg in company_msgs:
            if self._name_matches(person.full_name, msg.from_user.name):
                results.append({
                    'handle': msg.from_user.username,
                    'confidence': 0.9,
                    'source': 'direct_message',
                    'context': msg.text
                })

        # Query 2: Person name search
        name_msgs = self.tg_db.search_messages(person.full_name)
        for msg in name_msgs:
            # Check if message FROM this person or ABOUT them
            # ... implementation

        # Query 3: Try guessed usernames in TG DB
        candidates = generate_telegram_candidates(
            person.twitter_username,
            person.full_name
        )
        for candidate in candidates:
            user_msgs = self.tg_db.get_messages_from_user(candidate)
            if user_msgs:
                company_mentions = sum(
                    1 for msg in user_msgs
                    if person.company.lower() in msg.text.lower()
                )
                if company_mentions > 0:
                    results.append({
                        'handle': candidate,
                        'confidence': 0.8 + min(company_mentions * 0.02, 0.2),
                        'source': 'user_posts',
                        'context': f"{company_mentions} company mentions"
                    })

        # Query 4: Group membership
        groups = self.tg_db.find_groups_by_keyword(person.company)
        for group in groups:
            members = self.tg_db.get_group_members(group.id)
            for member in members:
                if self._name_matches(person.full_name, member.name):
                    results.append({
                        'handle': member.username,
                        'confidence': 0.75,
                        'source': 'group_membership',
                        'context': f"Member of {group.title}"
                    })

        # Rank and return best result
        return self._rank_results(results)[0] if results else None

    def _try_username_patterns(self, person: TeamMember):
        """Try pattern-based username generation"""
        candidates = generate_telegram_candidates(
            person.twitter_username,
            person.full_name
        )

        for candidate in candidates:
            if self.telegram_validator.username_exists(candidate):
                return DiscoveryResult(
                    telegram_handle=candidate,
                    confidence=0.5,  # Low confidence without verification
                    method='pattern_match'
                )

        return None
```

#### Step 3: Testing Discovery Agent

**Test cases:**
1. Known contact in TG database → Should find with high confidence
2. Known contact NOT in TG database → Should find via patterns
3. Invalid person → Should return None
4. Multiple candidates → Should rank correctly

**Test with real data:**
- Use the 21 contacts from your CSV
- Measure success rate
- Target: 85%+ match rate

---

## Week 3: Company Research + Orchestrator

### Company Research Agent

```python
# agents/company_research.py
class CompanyResearchAgent:
    def research_company(self, company_name: str) -> List[TeamMember]:
        """Find team members for a company"""

        # Step 1: Try RootData
        rootdata_results = self.rootdata.get_team_members(company_name)
        if rootdata_results:
            return self._parse_rootdata_team(rootdata_results)

        # Step 2: Try Twitter people search
        twitter_results = self.twitter.search_people(company_name)
        if twitter_results:
            return self._parse_twitter_people(twitter_results)

        # Step 3: Try web search for team page
        web_results = self.scraper.search(f"{company_name} team")
        if web_results:
            return self._parse_team_page(web_results)

        return []  # Could not find team info
```

### Orchestrator Agent

```python
# agents/orchestrator.py
class OrchestratorAgent:
    def process_company_list(self, companies: List[str]) -> List[DiscoveryResult]:
        """Main entry point: process list of companies"""
        all_results = []

        for company in companies:
            print(f"Processing {company}...")

            # Step 1: Research company to find team
            team_members = self.company_research.research_company(company)

            # Step 2: Discover contacts for each team member
            for member in team_members[:5]:  # Top 5 people
                result = self.contact_discovery.discover_telegram(member)
                if result:
                    all_results.append(result)

                    # Stop if we found 2+ contacts for this company
                    company_results = [r for r in all_results if r.company == company]
                    if len(company_results) >= 2:
                        break

        return all_results

    def export_to_csv(self, results: List[DiscoveryResult], output_path: str):
        """Export results to CSV format"""
        # Match format of your output.csv
        pass
```

---

## Testing Strategy

### Phase 1: Unit Tests
- Each tool in isolation
- Mock API responses
- Test error handling

### Phase 2: Integration Tests
- Full agent workflows
- Real API calls (with test data)
- Performance testing

### Phase 3: End-to-End Validation
- Run on your 10 companies from transcript
- Compare results to manual CSV
- Measure: Success rate, confidence scores, processing time

**Success Criteria:**
- Match or exceed 76% Telegram success rate
- Find at least 2 contacts per company
- Process 10 companies in < 5 minutes
- No false positives in high-confidence matches

---

## Development Tips

### 1. Start with TG Database
The Internal TG tool is your competitive advantage. Build and test this first. Everything else is secondary.

### 2. Use Real Test Data
Use your existing CSV with 21 contacts as ground truth. This lets you measure success objectively.

### 3. Log Everything
Track which strategy found each contact. This helps optimize the agent over time.

```python
logger.info(f"Found {handle} via {method} with confidence {conf}")
```

### 4. Implement Confidence Calibration
Start conservative with confidence scores. Validate against manual results, then adjust thresholds.

### 5. Handle Rate Limits
- Implement exponential backoff
- Cache API responses
- Batch requests where possible

### 6. Fail Gracefully
Don't crash on missing data. Return partial results and log failures for manual review.

---

## Measuring Success

### Metrics to Track

**Primary:**
- Telegram discovery rate (target: 85%+)
- Contacts per company (target: 2+)
- High-confidence match rate (target: 60%+)

**Secondary:**
- Processing time per company
- API costs
- False positive rate
- Strategy success rates (TG search vs patterns)

### Comparison to Manual Process

| Metric | Manual | Target | Stretch |
|--------|--------|--------|---------|
| Companies/hour | 13 | 50+ | 100+ |
| Telegram success | 76% | 85% | 90%+ |
| High-conf matches | 0% | 60% | 75%+ |
| Cost per company | $0 | <$0.05 | <$0.03 |

### Weekly Milestones

**Week 1:** Tools integrated, basic tests passing
**Week 2:** Contact discovery working, 75%+ success rate
**Week 3:** Full pipeline working, matches manual performance
**Week 4:** Optimization, beats manual by 10%+

---

## Quick Win: MVP in 3 Days

If you need results FAST, build this minimal version:

**Day 1:**
- RootData integration
- Internal TG database integration (basic search only)

**Day 2:**
- Contact discovery with 2 strategies:
  1. TG company name search
  2. Pattern-based username guessing
- Basic confidence scoring

**Day 3:**
- Simple orchestrator
- CSV export
- Test on 10 companies

This gets you 70%+ of the value with 30% of the work.

Then iterate to add:
- More TG search strategies
- Verification logic
- Group membership analysis
- Network intelligence features
