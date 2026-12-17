# GitHub Copilot Instructions for Reclaim, Reuse, Recycle (Continued) Mod

This document provides guidelines and best practices for using GitHub Copilot to assist in the development of the "Reclaim, Reuse, Recycle (Continued)" mod for RimWorld. It covers the mod's purpose, key features, coding patterns, XML integration, Harmony patching, and suggestions for utilizing Copilot effectively.

## Mod Overview and Purpose

**Reclaim, Reuse, Recycle (Continued)** is an update of DoctorVanGogh's original "Reclaim, Reuse, Recycle" mod. The mod introduces a system for harvesting implants and bionics from corpses and preparing them for reuse by your colonists. It adds a new "Harvesting bench" with a job for harvesting corpses for artificial parts and a "Refurbishment bench" where those parts can be refurbished for reuse or sale.

## Key Features and Systems

1. **Harvesting Bench**: A new building where colonists can harvest corpses for artificial parts.
2. **Refurbishment Bench**: A new building where harvested parts can be refurbished to allow reuse or sale.
3. **Part Complexity**: Parts are categorized into three complexity tiers: primitive, advanced, and glittertech.
4. **Research Integration**: Part harvesting and refurbishment are gated by tiered research projects.
5. **Special Filters**: Adds special filters to the 'corpses' category of stockpile and recipe ingredients.
6. **Vanilla Recipe Changes**: Modifies the vanilla 'butcher corpse' recipe to only use corpses without any parts.

## Coding Patterns and Conventions

- **Mod Structure**: Follow the standard RimWorld mod structure with separate folders for source code (C#) and XML definitions.
- **Namespace**: Use the namespace `ReclaimReuseRecycle`.
- **File Naming**: Name C# files based on their primary class or functionality (e.g., `Building_HarvestingBench.cs`).
- **Class and Method Naming**: Use PascalCase for class names and camelCase for method names.
- **Code Comments**: Include meaningful comments to explain complex logic and ensure readability.
- **Error Handling**: Implement robust error handling, especially in areas where mod dependencies or external data might be involved.

## XML Integration

The mod heavily relies on XML definitions for recipes, research projects, and special thing filters. Here are some guidelines for working with XML:

- **XML Location**: Place XML files in the appropriate subdirectories within the `Defs` folder.
- **Def Naming**: Use descriptive names for your XML definitions (e.g., `RecipeDef_Harvest.xml`).
- **Def Attributes**: Ensure all required attributes are present and correctly formatted.
- **XML Validation**: Use RimWorld's XML validation tools to check for errors before saving.

### Example XML File: `Recipes_Harvest.xml`

xml
<Defs>
  <RecipeDef>
    <defName>Recipe_Harvest</defName>
    <label>Harvest</label>
    <description>Harvests parts from corpses.</description>
    <workAmount>200</workAmount>
    <researchPrerequisites>
      <li>Research_Harvesting</li>
    </researchPrerequisites>
    <products>
      <li>
        <thingDef>Part_Harvested</thingDef>
        <count>1</count>
      </li>
    </products>
  </RecipeDef>
</Defs>


## Harmony Patching

Harmony patching is used extensively in the mod to modify vanilla RimWorld behavior. Here are some guidelines for implementing Harmony patches:

- **Patch Location**: Place patch classes in the `Patches` folder.
- **Patch Naming**: Name patch classes and methods descriptively (e.g., `Corpse_SpecialDisplayStats_Patch`).
- **Patch Attributes**: Use `[HarmonyPatch]` and `[HarmonyPrefix]` or `[HarmonyPostfix]` attributes to specify the method to patch.
- **Patch Logic**: Ensure patch logic is efficient and does not introduce performance issues.

### Example Patch Class: `Corpse_SpecialDisplayStats_Patch.cs`

csharp
using HarmonyLib;
using RimWorld;
using Verse;

namespace ReclaimReuseRecycle.Patches
{
    [HarmonyPatch(typeof(Corpse), "SpecialDisplayStats")]
    public static class Corpse_SpecialDisplayStats_Patch
    {
        [HarmonyPostfix]
        public static void Postfix(Corpse __instance, ref IEnumerable<StatDrawEntry> __result)
        {
            // Add custom stats to the corpse's display stats
            __result = __result.Concat(new List<StatDrawEntry>
            {
                new StatDrawEntry(StatCategoryDefOf.Basics, "Part Count", __instance.GetPartCount(), ToStringNumberByStyle(__instance.GetPartCount(), ToStringNumberStyle.Integer), ToStringNumberByStyle(__instance.GetPartCount(), ToStringNumberStyle.Integer), null)
            });
        }
    }
}


## Suggestions for Copilot

1. **Code Completion**: Use Copilot to complete method implementations and generate boilerplate code for new classes and methods.
2. **XML Generation**: Use Copilot to generate XML definitions for new recipes, research projects, and special thing filters.
3. **Patch Implementation**: Use Copilot to generate Harmony patches for modifying vanilla behavior.
4. **Error Handling**: Use Copilot to suggest error handling patterns and ensure robustness in code.
5. **Code Refactoring**: Use Copilot to refactor existing code for better readability and maintainability.

### Example Usage

- **Generating a New Recipe**: Type `RecipeDef` and ask Copilot to complete the XML structure.
- **Implementing a New Method**: Type `public void` followed by the method name and ask Copilot to complete the method body.
- **Creating a Patch**: Type `HarmonyPatch` and ask Copilot to generate the patch class and method.

By following these guidelines and utilizing GitHub Copilot effectively, you can enhance the development of the "Reclaim, Reuse, Recycle (Continued)" mod, ensuring a high-quality and efficient coding experience.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

