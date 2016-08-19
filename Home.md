# Advisor Service UI
This service aggregates the functionalities of the [Healthprofile Storage Service](https://github.com/introsde-mmascotti/healthprofile_storage_service), 
the [Recipe Service](https://github.com/introsde-mmascotti/recipe_service)
and the [Advisor Service](https://github.com/introsde-mmascotti/advisor_service) in a single webservice 
in order that they can be consumed by an user agent without calling different webservices.

##Objects
For the description of the objects used by this webservice see their description in the defininig webservice:
* Person
* Measure
* Recipe
* Ingredient

##Methods
Person getPerson(Integer person_id)	
List<Measure> getHealthprofile(Integer person_id)
Measure getMeasure(Integer person_id, String type)
List<Measure> getMeasureHistory(Integer person_id, String type, Calendar from, Calendar to)
Person savePerson(Person p) 
void saveHealthprofile(int person_id, List<Measure> measures)
void saveMeasure(int person_id, Measure measure, boolean update)
public List<Recipe> findRecipe(String search_item, String author)
List<Ingredient> findIngredient(String search_term)	
Recipe saveRecipe(Recipe r)
Recipe addRecipeIngredient(Recipe r, Ingredient ingr, double amount)
Recipe removeRecipeIngredient( Recipe r, Ingredient ingr)
Recipe replaceRecipeIngredient(Recipe r, Ingredient ingr, double amount)
public String getHealthAdvice(Person p, List<Recipe> recipes)