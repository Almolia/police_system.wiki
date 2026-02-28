# 🤖 AI Code Samples

During the development of this system, we utilized AI (specifically Google Gemini) as an advanced pair-programmer. It was primarily used to bridge the gap between abstract mathematical formulas and framework-specific code, as well as to generate boilerplate UI hooks. 

Below are two distinct examples where AI significantly accelerated our development process.

### Sample 1: Translating Math to Django ORM (Backend)
**The Problem:** The project required a specific ranking formula for the "Most Wanted" list: $max(L_{j}) \cdot max(D_{i})$. We needed to calculate the maximum crime level and the maximum days a case has been open for a specific suspect, but doing this manually in Python loops would cause massive performance issues (N+1 query problem).

**The AI Contribution:** We prompted the AI to write an optimized Django ORM aggregation that executes these calculations directly inside the PostgreSQL database.

**Generated Code:**
```python
    def calculate_metrics(self):
        """
        AI-Optimized Aggregation for Suspect Ranking
        Formula: max(Days Open) * max(Crime Level)
        """
        # 1. Calculate Max Crime Level (Di) using Django Aggregate
        agg_level = self.interrogations.aggregate(
            max_val=Max("case__crime_level")
        )
        max_di = agg_level["max_val"] or 0

        # 2. Calculate Max Days Open (Lj) safely excluding closed cases
        active_interrogations = self.interrogations.exclude(
            case__status__in=['CLOSED_VERDICT', 'CLOSED_REJECTED', 'VOIDED']
        )
        
        agg_date = active_interrogations.aggregate(
            oldest=Min('case__created_at')
        )
        oldest_date = agg_date['oldest']

        max_lj = max(1, (timezone.now() - oldest_date).days) if oldest_date else 0

        # 3. Update the Cached Field
        self.cached_ranking_score = max_lj * max_di
        self.save(update_fields=['cached_ranking_score'])
        return self.cached_ranking_score