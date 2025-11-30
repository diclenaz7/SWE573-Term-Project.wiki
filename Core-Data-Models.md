## Models Overview

### UserProfile
Extends Django's built-in User model with additional community-specific information:
- Bio, location, coordinates for map display
- Phone number and verification status
- Automatically created when a User is created

### Tag
Semantic tags for categorizing offers and needs:
- Examples: "gardening", "tutoring", "repairs", "childcare"
- Used for search and filtering

### Offer
Services or help that users are offering:
- Title, description, location (with coordinates)
- Status: active, fulfilled, paused, expired
- Tags for categorization
- Expiration date support
- Reciprocal exchange indicator

### Need
Services or help that users are requesting:
- Similar structure to Offer
- Status: open, in_progress, fulfilled, closed
- Urgency flag
- Expiration date support

### OfferInterest
Represents a user's interest in an offer:
- Users can express interest in offers created by others
- Status: pending, accepted, declined, withdrawn
- Includes message from interested user
- Prevents duplicate interests (one per user per offer)

### NeedInterest
Represents a user's interest in helping with a need:
- Users can express interest in fulfilling needs created by others
- Status: pending, accepted, declined, withdrawn
- Includes message from interested user
- Prevents duplicate interests (one per user per need)

### Message
Messages between users:
- Can be associated with an OfferInterest or NeedInterest
- Can also be standalone messages between users
- Read/unread status
- Timestamps

## Database Setup

After creating/modifying models, run migrations:

```bash
# Create migration files
python manage.py makemigrations core

# Apply migrations to database
python manage.py migrate
```

## Usage Examples

### Creating a User Profile

```python
from django.contrib.auth.models import User
from core.models import UserProfile

# Create user
user = User.objects.create_user('john', 'john@example.com', 'password')

# Profile is automatically created, or create manually:
profile = UserProfile.objects.create(
    user=user,
    bio="Community gardener and tutor",
    location="San Francisco, CA",
    latitude=37.7749,
    longitude=-122.4194
)
```

### Creating an Offer

```python
from core.models import Offer, Tag

# Get or create tags
gardening_tag, _ = Tag.objects.get_or_create(name="gardening", slug="gardening")
tutoring_tag, _ = Tag.objects.get_or_create(name="tutoring", slug="tutoring")

# Create offer
offer = Offer.objects.create(
    user=user,
    title="Free Gardening Help",
    description="I can help with planting, weeding, and garden maintenance. Available weekends.",
    location="San Francisco, CA",
    latitude=37.7749,
    longitude=-122.4194,
    is_reciprocal=True,
    contact_preference='message'
)
offer.tags.add(gardening_tag)
```

### Creating a Need

```python
from core.models import Need

need = Need.objects.create(
    user=user,
    title="Need Math Tutoring",
    description="Looking for help with algebra for my 14-year-old. Evenings preferred.",
    location="San Francisco, CA",
    latitude=37.7749,
    longitude=-122.4194,
    is_urgent=False,
    contact_preference='email'
)
need.tags.add(tutoring_tag)
```

### Expressing Interest in an Offer

```python
from core.models import OfferInterest

# User expresses interest in someone else's offer
interest = OfferInterest.objects.create(
    offer=offer,
    user=interested_user,
    message="Hi! I'm interested in your gardening help. Can we connect?",
    status='pending'
)
```

### Expressing Interest in a Need

```python
from core.models import NeedInterest

# User expresses interest in helping with someone else's need
interest = NeedInterest.objects.create(
    need=need,
    user=helping_user,
    message="I can help with math tutoring! I have experience teaching algebra.",
    status='pending'
)
```

### Accepting/Declining Interest

```python
# Offer creator accepts an interest
interest = OfferInterest.objects.get(id=interest_id)
interest.status = 'accepted'
interest.save()

# Or decline
interest.status = 'declined'
interest.save()
```

### Querying Offers and Needs

```python
# Get all active offers
active_offers = Offer.objects.filter(status='active')

# Get offers near a location (within ~10km)
from django.db.models import Q
from django.contrib.gis.geos import Point
from django.contrib.gis.measure import D

target_lat = 37.7749
target_lon = -122.4194
# Note: For distance queries, you'd typically use PostGIS extension
# This is a simplified example

# Get offers with specific tags
gardening_offers = Offer.objects.filter(tags__name='gardening', status='active')

# Get urgent needs
urgent_needs = Need.objects.filter(is_urgent=True, status='open')
```

## Admin Interface

All models are registered in the Django admin. Access at `/admin/` after creating a superuser:

```bash
python manage.py createsuperuser
```

## Model Relationships

```
User (Django built-in)
  └── UserProfile (OneToOne)
  └── Offer (ForeignKey - creator)
  └── Need (ForeignKey - creator)
  └── OfferInterest (ForeignKey - user expressing interest)
  └── NeedInterest (ForeignKey - user expressing interest)
  └── Message (ForeignKey - sender/recipient)

Tag
  └── Offer (ManyToMany)
  └── Need (ManyToMany)

Offer
  └── OfferInterest (ForeignKey - users interested in this offer)

Need
  └── NeedInterest (ForeignKey - users interested in helping with this need)

OfferInterest
  └── Message (ForeignKey - optional)

NeedInterest
  └── Message (ForeignKey - optional)
```

## Querying Interests

```python
# Get all interests for a specific offer
offer_interests = OfferInterest.objects.filter(offer=offer, status='pending')

# Get all offers a user is interested in
user_offer_interests = OfferInterest.objects.filter(user=user)

# Get all needs a user has expressed interest in helping with
user_need_interests = NeedInterest.objects.filter(user=user)

# Get all pending interests for offers created by a user
my_offers = Offer.objects.filter(user=user)
pending_interests = OfferInterest.objects.filter(offer__in=my_offers, status='pending')

# Get all pending interests for needs created by a user
my_needs = Need.objects.filter(user=user)
pending_help = NeedInterest.objects.filter(need__in=my_needs, status='pending')
```

## Next Steps

1. Create API views/serializers for these models
2. Add search functionality (full-text search, location-based)
3. Implement notification system for interests (when someone expresses interest)
4. Add image upload support for offers/needs
5. Create rating/review system for completed exchanges
