These are the enumerations defined in VERIS version 1.3 for subfields in Internal Actor, External Actor, and Partner Actor

# Motive
**Applies to External, Internal, and Partner**  
** Question Text:** What motives drove the actor(s) to act?  
**Purpose:** Motive is an key component of understanding and defending against intelligent threat actors.  
**Developer notes:** While this is common to all categories of actors, it is inherited and associated with each. In other words, if an incident involves both an external actors and an internal actor, different motives may be assigned for each.

## Values
* NA : Not Applicable (unintentional action)
* Espionage : Espionage or competitive advantage
* Fear : Fear or duress
* Financial : Financial or personal gain
* Fun : Fun, curiosity, or pride
* Grudge : Grudge or personal offense
* Ideology : Ideology or protest
* Convenience : Convenience of expediency
* Secondary : Aid in a different attack
* Unknown : Unknown
* Other : Other

# Actor.external.variety
**Applies to external actors**  
**Question text:** What varieties of external actors were involved?
**Purpose:** Identifying the specific variety helps assess the resources, capabilities, and tendencies of the actor.

_If the actor is a former employee, then make sure to select the External variety of “Former employee” instead of an insider. If the former employee uses their still-active account, that falls under Misuse._

## Values
* Acquaintance: Relative or acquaintance of employee
* Activist : Activist group
* Auditor : Auditor
* Competitor : Competitor
* Customer : Customer (B2C)
* Force majeure : Force majeure (nature and chance)
* Former employee : Former employee (no longer had access)
* Nation-state : Nation-state
* Organized crime : Organized or professional criminal group
* State-affiliated : State-sponsored or affiliated group
* Terrorist : Terrorist group
* Unaffiliated : Unaffiliated person(s)
* Unknown : Unknown
* Other : Other