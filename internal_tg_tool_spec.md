# Internal TG Tool - Requirements Specification

## Overview

The Internal TG Tool is a database and query interface that provides access to Telegram message histories from multiple well-connected users. It serves as the primary contact discovery method for finding Telegram handles of team members in crypto/DeFi projects.

## Core Capabilities

### 1. Full-Text Message Search

**Purpose:** Search across all messages from all users to find company/person mentions.

**Function Signature:**
```python
def search_messages(
    query: str,
    user_ids: Optional[List[int]] = None,      # Filter by specific users
    chat_ids: Optional[List[int]] = None,      # Filter by specific chats/groups
    date_from: Optional[datetime] = None,      # Filter by date range
    date_to: Optional[datetime] = None,
    limit: int = 100                           # Max results
) -> List[Message]
```

**Example Queries:**
- `search_messages("bullpen")` → All messages mentioning "bullpen"
- `search_messages("Luca Prosperi")` → Messages mentioning this person
- `search_messages("marginfi", date_from="2024-01-01")` → Recent mentions

**Return Format:**
```python
Message(
    id=12345,
    from_user=User(id=789, username="leviadam", first_name="Adam", last_name="Levy"),
    chat=Chat(id=456, title="Solana Builders", is_group=True),
    text="Excited to announce BackedFi launch...",
    date=datetime(2024, 3, 15, 10, 30),
    reply_to=None  # Optional: message this is replying to
)
```

**Requirements:**
- Case-insensitive search
- Support partial word matches
- Return most recent matches first
- Include message context (30 chars before/after match)

---

### 2. Get Messages from Specific User

**Purpose:** Retrieve all messages sent by a specific Telegram username to verify identity and find company mentions.

**Function Signature:**
```python
def get_messages_from_user(
    username: str,
    limit: int = 1000,
    date_from: Optional[datetime] = None
) -> List[Message]
```

**Example Usage:**
- `get_messages_from_user("niteshnath")` → All messages from @niteshnath
- Check if they mention "DFlow" to verify identity

**Return Format:** Same `Message` object as above

**Requirements:**
- Username lookup should be case-insensitive
- Handle usernames with or without @ prefix
- Return empty list if user not found (don't error)

---

### 3. Get User Profile

**Purpose:** Retrieve profile information for a Telegram username.

**Function Signature:**
```python
def get_user_profile(
    username: str
) -> Optional[UserProfile]
```

**Return Format:**
```python
UserProfile(
    id=789,
    username="leviadam",
    first_name="Adam",
    last_name="Levy",
    full_name="Adam Levy",  # Computed: first + last
    photo_url="https://...",  # Profile picture URL
    last_seen=datetime(2024, 11, 10, 15, 20),  # Last activity
    bio=None  # Optional: user bio if available
)
```

**Requirements:**
- Return `None` if user not found
- `photo_url` should be accessible for image comparison
- `last_seen` can be approximate (within 1 day accuracy)

---

### 4. Find Groups by Keyword

**Purpose:** Find Telegram groups/channels that match a keyword (company name, ecosystem).

**Function Signature:**
```python
def find_groups_by_keyword(
    keyword: str,
    min_members: int = 10  # Filter out small groups
) -> List[Group]
```

**Example Queries:**
- `find_groups_by_keyword("solana")` → All Solana-related groups
- `find_groups_by_keyword("marginfi")` → Marginfi community groups

**Return Format:**
```python
Group(
    id=12345,
    title="Solana DeFi Builders",
    member_count=234,
    description="Community for Solana DeFi...",
    created_date=datetime(2023, 5, 10),
    is_public=True
)
```

**Requirements:**
- Search in group title and description
- Return groups by relevance (exact match in title > partial > description mention)
- Filter out inactive groups (no messages in 90+ days)

---

### 5. Get Group Members

**Purpose:** Get list of members in a specific group.

**Function Signature:**
```python
def get_group_members(
    group_id: int,
    active_only: bool = True  # Only members who posted in last 30 days
) -> List[User]
```

**Return Format:**
```python
[
    User(id=1, username="alice", first_name="Alice", ...),
    User(id=2, username="bob", first_name="Bob", ...),
    ...
]
```

**Requirements:**
- `active_only=True`: Only return members with recent activity
- `active_only=False`: Return all members (may be slow for large groups)
- Include members without usernames (filter them out on client side if needed)

---

### 6. Get User's Group Memberships

**Purpose:** Find which groups a specific user is a member of.

**Function Signature:**
```python
def get_user_groups(
    username: str
) -> List[Group]
```

**Example Usage:**
- `get_user_groups("leviadam")` → All groups Adam Levy is in

**Return Format:** Same `Group` object as above

**Requirements:**
- Return groups where user has posted at least once
- Sorted by user's activity level (most active first)

---

### 7. Check User Existence

**Purpose:** Quick check if a username exists in the database.

**Function Signature:**
```python
def user_exists(
    username: str
) -> bool
```

**Example Usage:**
- `user_exists("leviadam")` → `True`
- `user_exists("nonexistentuser123")` → `False`

**Requirements:**
- Fast lookup (< 100ms)
- Case-insensitive
- Return `False` for users with 0 messages (not in network)

---

### 8. Extract Username Mentions

**Purpose:** Parse text to extract all @username mentions.

**Function Signature:**
```python
def extract_username_mentions(
    text: str
) -> List[str]
```

**Example Usage:**
```python
text = "Welcome @leviadam and @niteshnath to the group!"
mentions = extract_username_mentions(text)
# Returns: ["leviadam", "niteshnath"]
```

**Requirements:**
- Extract all @username patterns
- Remove @ prefix from returned usernames
- Handle edge cases: @username. @username, etc.

---

## Data Models

### Message
```python
@dataclass
class Message:
    id: int                          # Unique message ID
    from_user: User                  # User who sent message
    chat: Chat                       # Where message was sent
    text: str                        # Message content
    date: datetime                   # When sent (UTC)
    reply_to: Optional[Message]      # Message this replies to (optional)
```

### User
```python
@dataclass
class User:
    id: int                          # Telegram user ID
    username: Optional[str]          # @username (may be None)
    first_name: str                  # Required
    last_name: Optional[str]         # Optional
    full_name: str                   # Computed: "{first_name} {last_name}"
    photo_url: Optional[str]         # Profile picture
    last_seen: Optional[datetime]    # Last activity
```

### Chat
```python
@dataclass
class Chat:
    id: int                          # Unique chat ID
    title: str                       # Group name or "DM with X"
    is_group: bool                   # True for groups, False for DMs
    member_count: Optional[int]      # For groups only
    description: Optional[str]       # Group description (optional)
```

### Group
```python
@dataclass
class Group:
    id: int                          # Same as Chat.id for groups
    title: str                       # Group name
    member_count: int                # Number of members
    description: Optional[str]       # Group description
    created_date: datetime           # When group was created
    is_public: bool                  # Public vs private group
```

---

## Performance Requirements

### Response Times (Target)
- `user_exists()`: < 100ms
- `get_user_profile()`: < 200ms
- `search_messages()`: < 2 seconds (for limit=100)
- `get_messages_from_user()`: < 3 seconds (for limit=1000)
- `find_groups_by_keyword()`: < 1 second
- `get_group_members()`: < 2 seconds (active_only=True)
- `get_user_groups()`: < 1 second

### Scalability
- Support databases with 100k+ messages
- Support 1000+ groups
- Support queries from 2-5 well-connected users (expandable)

### Caching
- User profiles: Cache for 24 hours
- Group memberships: Cache for 24 hours
- Message search: No caching (always fresh)

---

## Data Coverage Requirements

### Minimum Viable
- **Users:** 2-3 well-connected individuals in crypto/DeFi
- **Messages:** Last 12+ months of message history
- **Groups:** All groups where these users are active (50+ groups minimum)

### Ideal
- **Users:** 5+ well-connected individuals
- **Messages:** Last 24+ months (full history preferred)
- **Groups:** 100+ groups covering major ecosystems (Solana, Base, Ethereum DeFi, etc.)

### Data Freshness
- **Update Frequency:** Daily batch sync (minimum)
- **Real-time:** Not required for MVP
- **Historical Data:** Retain all messages (no deletion)

---

## Error Handling

### Expected Behaviors
- **User not found:** Return `None` or empty list (don't throw exception)
- **Group not found:** Return empty list
- **Invalid query:** Return empty results
- **Timeout:** Raise `TimeoutError` after 10 seconds
- **Rate limit:** Raise `RateLimitError` with retry-after info

### Logging
- Log all queries with parameters (for debugging)
- Log query execution time
- Log error conditions with full context

---

## Security & Privacy

### Access Control
- Authenticate API calls (token-based auth)
- Rate limiting per API key (1000 requests/hour suggested)
- Audit log of all queries

### Privacy Considerations
- Only index messages from consenting users
- No storage of sensitive data (passwords, private keys, etc.)
- Respect user privacy settings (don't expose private chats)

### Data Handling
- Sensitive data (DMs) should be opt-in only
- Public groups: OK to index
- Private groups: Only if user is member

---

## API Access Methods

### Option 1: REST API
```bash
POST /api/search_messages
{
  "query": "marginfi",
  "limit": 100
}

Response:
{
  "messages": [...],
  "count": 42,
  "query_time_ms": 234
}
```

### Option 2: Python Client Library
```python
from internal_tg import TelegramDB

db = TelegramDB(api_key="...")
messages = db.search_messages("marginfi", limit=100)
```

### Option 3: GraphQL (Optional)
```graphql
query {
  searchMessages(query: "marginfi", limit: 100) {
    id
    text
    fromUser {
      username
      fullName
    }
    chat {
      title
    }
  }
}
```

**Recommended:** Python client library for ease of use.

---

## Testing Requirements

### Unit Tests
- Each function with valid inputs
- Edge cases (empty results, special characters, etc.)
- Error conditions (invalid user, timeout, etc.)

### Integration Tests
- End-to-end search flow
- Performance benchmarks
- Load testing (concurrent queries)

### Test Data
Provide a test environment with:
- 5-10 known test users
- 100+ test messages
- 5+ test groups
- Known search queries with expected results

---

## Nice-to-Have Features (Future)

### Advanced Search
- Boolean operators: `"marginfi AND founder"`
- Phrase matching: `"excited to announce"`
- Regex support: `/margin(fi)?/`

### Fuzzy Matching
- Handle typos: "margifi" → "marginfi"
- Name variations: "Mac Brennan" → "MacBrennan"

### Analytics
- Most mentioned projects
- Most active users in specific groups
- Trending topics over time

### Graph Queries
- Find connection paths: User A → Mutual Groups → User B
- Degree of separation calculation
- Relationship strength scoring

---

## Success Criteria

The Internal TG Tool is successful if it enables:

1. **High Discovery Rate:** Find 60%+ of target contacts directly via search
2. **Fast Queries:** 95% of queries complete in < 2 seconds
3. **Reliable:** 99.9% uptime
4. **Accurate:** Search results match expected results in 95%+ of test cases
5. **Useful Context:** Provide message context and group memberships for verification

---

## Example Use Cases

### Use Case 1: Find Founder by Company Name
```python
# Search for messages mentioning "bullpen"
messages = db.search_messages("bullpen", limit=50)

# Find messages from people who mention bullpen
for msg in messages:
    if msg.from_user.username:
        print(f"Found: {msg.from_user.username} - {msg.from_user.full_name}")
        print(f"Context: {msg.text}")

# Result: Found "sal_xyz" who posted "Building bullpen.fi"
```

### Use Case 2: Verify Username Guess
```python
# We guessed telegram handle from Twitter: "niteshnath"
if db.user_exists("niteshnath"):
    profile = db.get_user_profile("niteshnath")
    messages = db.get_messages_from_user("niteshnath", limit=100)

    # Check if they mention "DFlow"
    dflow_mentions = sum(1 for msg in messages if "dflow" in msg.text.lower())

    if dflow_mentions > 0:
        print(f"High confidence: {profile.username} mentions DFlow {dflow_mentions} times")
```

### Use Case 3: Find Team via Group Membership
```python
# Find Marginfi-related groups
groups = db.find_groups_by_keyword("marginfi")

for group in groups:
    print(f"Group: {group.title} ({group.member_count} members)")

    # Get active members
    members = db.get_group_members(group.id, active_only=True)

    for member in members:
        if member.username:
            print(f"  - {member.username}: {member.full_name}")
```

### Use Case 4: Find Introduction Path
```python
# Want to reach "leviadam"
target_groups = db.get_user_groups("leviadam")

# Check which groups you're both in
my_groups = db.get_user_groups("your_username")
mutual_groups = set(g.id for g in target_groups) & set(g.id for g in my_groups)

if mutual_groups:
    print(f"You share {len(mutual_groups)} groups with leviadam")
    # Can analyze group members for potential introducers
```

---

## Questions for Implementation Team

1. **Database Schema:** What's the underlying database? (PostgreSQL, MongoDB, etc.)
2. **Data Volume:** Current message count? Growth rate?
3. **Indexing Strategy:** Full-text search implementation? (ElasticSearch, PostgreSQL FTS, etc.)
4. **Authentication:** Preferred auth method? (API key, OAuth, JWT?)
5. **Deployment:** Hosted service or client library? Both?
6. **Rate Limits:** What's reasonable? (queries per hour/day)
7. **Real-time Updates:** Any plans for live message streaming?
8. **Data Retention:** How long to keep messages? Forever or rolling window?

---

## Deliverables

### Phase 1 (MVP)
- [ ] Core functions 1-7 implemented
- [ ] REST API or Python client
- [ ] Basic documentation
- [ ] Test environment with sample data

### Phase 2 (Production)
- [ ] Performance optimization
- [ ] Caching layer
- [ ] Error handling & logging
- [ ] Load testing & scaling

### Phase 3 (Enhanced)
- [ ] Advanced search features
- [ ] Fuzzy matching
- [ ] Analytics queries
- [ ] Graph/network queries

---

## Timeline Estimate

- **Week 1:** Design review, schema setup, basic queries
- **Week 2:** Core functions implementation
- **Week 3:** API layer, authentication, testing
- **Week 4:** Performance optimization, documentation
- **Week 5:** Production deployment, monitoring

**Critical Path:** Week 1-2 (need basic search capability to start building discovery agent)
