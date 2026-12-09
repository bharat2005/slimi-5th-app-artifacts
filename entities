entities

-Identity Context

 erDiagram
  USER_BIOMETRIC_PROFILES {
    uuid profile_id PK
    uuid user_id FK
    date date_of_birth
    varchar biological_sex "male | female | other"
    decimal height_cm
    varchar activity_level "sedentary | light | moderate | active | very_active"
    int bmr_kcal
    int tdee_kcal
    varchar formula_version "e.g. mifflin_st_jeor_v1"
    timestamptz effective_from
    timestamptz effective_to "null if currently active"
    timestamptz created_at
  }
