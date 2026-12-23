"""
Blue Shades Encyclopedia
========================
A comprehensive database of named blue shades with Pantone numbers,
hex codes, nature occurrences, and art references.

Usage:
    python blue_shades.py                     # Show all blues
    python blue_shades.py --name "cobalt"     # Search by name
    python blue_shades.py --hex "#0047AB"     # Find closest blue to a hex color
    python blue_shades.py --pantone "287 C"   # Search by Pantone number
    python blue_shades.py --export blues.csv  # Export to CSV
"""

import argparse
import csv
import math
import sys


# ─────────────────────────────────────────────────────────────────────────────
#  BLUE SHADES DATABASE
# ─────────────────────────────────────────────────────────────────────────────

BLUE_SHADES = [
    {
        "name": "Alice Blue",
        "hex": "#F0F8FF",
        "pantone": "9403 C",
        "nature": "Clear winter skies just before dawn; the inner petals of white hydrangeas; shallow arctic ice.",
        "art": "Favored in Rococo watercolor washes; used in Whistler's pale atmospheric seascapes.",
    },
    {
        "name": "Baby Blue",
        "hex": "#89CFF0",
        "pantone": "290 C",
        "nature": "Pale morning sky at sunrise; robin eggs of the Eastern Bluebird; ice seen through thin snow.",
        "art": "Commonly used in Impressionist nursery paintings; background washes in Renoir portraits.",
    },
    {
        "name": "Powder Blue",
        "hex": "#B0E0E6",
        "pantone": "277 C",
        "nature": "Hazy summer horizon; the underside of a Blue Morpho butterfly wing; glacial meltwater pools.",
        "art": "Delacroix used powdery blues in sky transitions; found in Meissen porcelain glaze traditions.",
    },
    {
        "name": "Sky Blue",
        "hex": "#87CEEB",
        "pantone": "278 C",
        "nature": "Mid-morning clear sky; shallow Caribbean lagoons; the faded blue of a dragonfly's abdomen.",
        "art": "Dominant in Constable's cloud studies; Tiepolo's heavenly ceiling frescoes; Magritte's iconic skies.",
    },
    {
        "name": "Columbia Blue",
        "hex": "#B9D9EB",
        "pantone": "291 C",
        "nature": "Winter sky before snowfall; thin cirrus clouds; the pale blue of a husky's eye.",
        "art": "Used in American institutional heraldry; appears in early 20th-century academic portraits.",
    },
    {
        "name": "Cornflower Blue",
        "hex": "#6495ED",
        "pantone": "7451 C",
        "nature": "The Centaurea cyanus (cornflower) blossom; blue jays' secondary feathers; summer twilight.",
        "art": "Vermeer's 'Girl with a Pearl Earring' headdress; Van Gogh's cornfield backgrounds.",
    },
    {
        "name": "Periwinkle",
        "hex": "#CCCCFF",
        "pantone": "7443 C",
        "nature": "The vinca (periwinkle) flower; hydrangea petals in slightly acidic soil; evening dusk sky.",
        "art": "Used by Art Nouveau illustrators; Georgia O'Keeffe's flower close-ups; lavender-toned pastels.",
    },
    {
        "name": "Cadet Blue",
        "hex": "#5F9EA0",
        "pantone": "7694 C",
        "nature": "Deep glacier crevasses; the skin of a Blue-tongued Skink; Arctic sea ice from above.",
        "art": "Cézanne's Provençal landscapes; used in military uniform illustration throughout the 19th century.",
    },
    {
        "name": "Steel Blue",
        "hex": "#4682B4",
        "pantone": "7683 C",
        "nature": "Temperate ocean on an overcast day; the plumage of a Great Blue Heron; wet slate rock.",
        "art": "Hopper's urban twilight paintings; industrial-era lithographs; James McNeill Whistler nocturnes.",
    },
    {
        "name": "Cerulean",
        "hex": "#007BA7",
        "pantone": "7702 C",
        "nature": "Clear tropical ocean shallows; the Himalayan Blue Poppy (Meconopsis); kingfisher crown feathers.",
        "art": "Raphael's Madonna robes; Renaissance lapis-derived pigment; Yves Klein's IKB is its cousin.",
    },
    {
        "name": "Dodger Blue",
        "hex": "#1E90FF",
        "pantone": "2727 C",
        "nature": "Open daytime sky at high altitude; the Ulysses butterfly wings; electric jellyfish bioluminescence.",
        "art": "Digital and pop art; Roy Lichtenstein's bold outlines; sports graphic design of the 1990s.",
    },
    {
        "name": "Azure",
        "hex": "#007FFF",
        "pantone": "285 C",
        "nature": "Mediterranean Sea on a clear summer day; the azurite mineral; Himalayan alpine skies.",
        "art": "Byzantine mosaics; Islamic tilework in the Alhambra; medieval manuscript illuminations.",
    },
    {
        "name": "Cobalt Blue",
        "hex": "#0047AB",
        "pantone": "287 C",
        "nature": "Deep ocean water far from shore; the Morpho butterfly; cobaltite mineral crystals.",
        "art": "Yves Klein's IKB paintings; Delft pottery; Van Gogh's 'Starry Night' swirling sky; Picasso's Blue Period.",
    },
    {
        "name": "Royal Blue",
        "hex": "#4169E1",
        "pantone": "286 C",
        "nature": "Deep Atlantic waters; the wings of a Blue-crowned Motmot bird; deep twilight sky.",
        "art": "Traditionally used in European royal heraldry; Velázquez court portraits; Gainsborough's 'Blue Boy'.",
    },
    {
        "name": "Klein Blue (IKB)",
        "hex": "#002FA7",
        "pantone": "2749 C",
        "nature": "Deep ocean trenches; the night sky away from city lights; lapis lazuli mineral.",
        "art": "Exclusively associated with Yves Klein, who patented IKB in 1960; used in his iconic monochrome paintings.",
    },
    {
        "name": "Sapphire",
        "hex": "#0F52BA",
        "pantone": "7686 C",
        "nature": "The gemstone corundum (sapphire); Blue Dacnis bird; deep tropical lagoons from depth.",
        "art": "Medieval jewel illuminations; Fabergé enamel works; Renaissance jewel-toned altarpieces.",
    },
    {
        "name": "Blue (NCS)",
        "hex": "#0087BD",
        "pantone": "3005 C",
        "nature": "Clear lake water viewed from above; blue jay body feathers; cornflower at peak bloom.",
        "art": "Matisse's cut-paper works; Hockney's California swimming pools; Scandinavian design palettes.",
    },
    {
        "name": "Teal",
        "hex": "#008080",
        "pantone": "7717 C",
        "nature": "Tropical reef water; the Eurasian Teal duck's speculum; copper patina on old rooftops.",
        "art": "Egyptian faience ceramics; Murano glass; Art Deco jewelry; Klimt's background ornaments.",
    },
    {
        "name": "Teal Blue",
        "hex": "#367588",
        "pantone": "7700 C",
        "nature": "Glacier-fed mountain lakes (like Lake Louise); peacock neck feathers; malachite mineral.",
        "art": "Pre-Raphaelite jewel tones; Sargent's watercolor landscapes; Japanese woodblock sea prints.",
    },
    {
        "name": "Persian Blue",
        "hex": "#1C39BB",
        "pantone": "2728 C",
        "nature": "Lapis lazuli from Badakhshan, Afghanistan; deep twilight just after sunset; indigo bunting bird.",
        "art": "Persian miniature paintings (14th–17th c.); Iznik tile patterns; Islamic geometric decorations.",
    },
    {
        "name": "Prussian Blue",
        "hex": "#003153",
        "pantone": "5395 C",
        "nature": "Very deep ocean water; moonlit sea on a calm night; the shadow side of ice.",
        "art": "Hokusai's 'The Great Wave'; Goya's war paintings; widely used since its accidental discovery in 1704.",
    },
    {
        "name": "Midnight Blue",
        "hex": "#191970",
        "pantone": "2766 C",
        "nature": "Night sky away from artificial light; deep abyssal ocean zones; dense blueberry flesh.",
        "art": "Van Gogh's 'Starry Night' deep sky areas; Maxfield Parrish's luminous nocturnes; Art Deco fashion.",
    },
    {
        "name": "Navy Blue",
        "hex": "#000080",
        "pantone": "2767 C",
        "nature": "Deep open ocean; night sky near horizon; the Black-throated Blue Warbler's darkest feathers.",
        "art": "Adopted by naval uniforms since 1748; Mondrian's grid lines; classic tailoring and fashion illustration.",
    },
    {
        "name": "Dark Blue",
        "hex": "#00008B",
        "pantone": "2748 C",
        "nature": "Night ocean far from shore; deep mountain shadows at dusk; dense wild blueberries.",
        "art": "Rembrandt's dark background palettes; Caravaggio-influenced chiaroscuro; late Rothko field paintings.",
    },
    {
        "name": "Indigo",
        "hex": "#4B0082",
        "pantone": "2685 C",
        "nature": "Indigofera tinctoria plant dye; deep twilight sky between blue and violet; indigo bunting feathers.",
        "art": "West African and Japanese resist-dye textiles; Hokusai woodblocks; Newton listed it as a rainbow color.",
    },
    {
        "name": "Ultramarine",
        "hex": "#3F00FF",
        "pantone": "2728 C",
        "nature": "Lapis lazuli (historically mined in Afghanistan); deep tropical reef water; indigo mineral.",
        "art": "Michelangelo's Sistine Chapel; Renaissance Madonnas; Titian's deep blues; Monet's Water Lilies.",
    },
    {
        "name": "Denim Blue",
        "hex": "#1560BD",
        "pantone": "7684 C",
        "nature": "Deep river water; fresh blueberries; indigo dye derived from woad plant.",
        "art": "Warhol's Americana pop art; 20th-century fashion photography; Levi's denim advertising campaigns.",
    },
    {
        "name": "Blue Gray",
        "hex": "#6699CC",
        "pantone": "7543 C",
        "nature": "Overcast coastal sky; wet beach sand at dusk; the Blue-gray Gnatcatcher bird.",
        "art": "Whistler's foggy London nocturnes; Corot's atmospheric landscapes; Scandinavian folk art.",
    },
    {
        "name": "Slate Blue",
        "hex": "#6A5ACD",
        "pantone": "2102 C",
        "nature": "Wet shale rock; twilight sky between dusk and night; slate mineral formation.",
        "art": "Victorian watercolor traditions; Arts and Crafts movement tiles; William Morris textile patterns.",
    },
    {
        "name": "Egyptian Blue",
        "hex": "#1034A6",
        "pantone": "2746 C",
        "nature": "The gemstone lazurite; deep Nile river water; scarab beetle carapace.",
        "art": "The oldest known synthetic pigment (c. 3100 BCE); Egyptian wall paintings; Roman mosaic floors.",
    },
    {
        "name": "Smalt",
        "hex": "#003399",
        "pantone": "7687 C",
        "nature": "Cobalt glass mineral; deep Atlantic waters; intense lapis veins in rock.",
        "art": "Vermeer's backgrounds (before ultramarine); Dutch Golden Age paintings; 16th-century manuscript blues.",
    },
    {
        "name": "Han Blue",
        "hex": "#446CCF",
        "pantone": "7682 C",
        "nature": "Chinese azurite mineral (barium copper silicate); clear high-altitude sky.",
        "art": "Han Dynasty Chinese pottery and artifacts; Chinese jade carvings; Tang Dynasty textile dyes.",
    },
    {
        "name": "Glaucous",
        "hex": "#6082B6",
        "pantone": "7668 C",
        "nature": "The waxy coating on grapes and plums; Blue Spruce needles; glaucous-winged gull feathers.",
        "art": "Botanical illustration; Cézanne's still-life grape studies; naturalist watercolor traditions.",
    },
    {
        "name": "Air Force Blue",
        "hex": "#5D8AA8",
        "pantone": "7695 C",
        "nature": "High altitude sky seen from aircraft; polar ice shelf; Blue Jay secondary wing feathers.",
        "art": "Military heraldry and aviation posters; 20th-century propaganda art; uniform design.",
    },
    {
        "name": "Turquoise",
        "hex": "#40E0D0",
        "pantone": "326 C",
        "nature": "The turquoise mineral; Caribbean shallow water; tropical reef close-up; peacock breast feathers.",
        "art": "Native American jewelry; Egyptian scarabs; Tiffany & Co. branding; Art Nouveau enamel work.",
    },
    {
        "name": "Aquamarine",
        "hex": "#7FFFD4",
        "pantone": "3375 C",
        "nature": "The aquamarine gemstone (beryl); clear shallow tropical sea; meltwater glacial lagoons.",
        "art": "Art Deco sea-themed jewelry; Murano glass; Hockney's Los Angeles swimming pool paintings.",
    },
    {
        "name": "Cyan",
        "hex": "#00FFFF",
        "pantone": "Process Cyan C",
        "nature": "Blue Morpho butterfly iridescence; tropical shallow water over white sand; glacial ice caves.",
        "art": "Color printing's CMYK process (one of four inks); digital art; neon signage; Warhol's process prints.",
    },
    {
        "name": "Electric Blue",
        "hex": "#7DF9FF",
        "pantone": "304 C",
        "nature": "Bioluminescent plankton at night; electric blue gecko (Lygodactylus williamsi); lightning bolt color.",
        "art": "Neon sign art; 1980s synthwave aesthetics; Bridget Riley's optical art; cyberpunk digital illustrations.",
    },
    {
        "name": "French Blue",
        "hex": "#0072BB",
        "pantone": "7689 C",
        "nature": "Provençal sky in summer; Mediterranean coast water; blue lavender fields seen from afar.",
        "art": "French royal Fleur-de-lis heraldry; Matisse's Nice period paintings; French porcelain Sèvres blue.",
    },
    {
        "name": "Bondi Blue",
        "hex": "#0095B6",
        "pantone": "7711 C",
        "nature": "Bondi Beach, Sydney surf water; Great Barrier Reef shallows; iMac G3 translucent casing (cultural).",
        "art": "Apple's 1998 iMac G3 design (iconic product design moment); Australian coastal photography.",
    },
    {
        "name": "International Klein Blue",
        "hex": "#002FA7",
        "pantone": "2749 C",
        "nature": "Lapis lazuli at its purest; starless night sky; the deepest ocean trenches.",
        "art": "Patented by Yves Klein in 1960; 'IKB 79' and other monochromes; defines a whole movement of Color Field painting.",
    },
    {
        "name": "Yonder Blue",
        "hex": "#6472A0",
        "pantone": "7669 C",
        "nature": "Distant mountain haze (atmospheric perspective); faded denim; pale evening horizon.",
        "art": "Landscape painting atmospheric depth (Leonardo's sfumato); American regionalist landscapes.",
    },
    {
        "name": "Duke Blue",
        "hex": "#003087",
        "pantone": "280 C",
        "nature": "Deep twilight sky; the Blue Marlin fish's dorsal; dense wild blueberries.",
        "art": "Academic institutional heraldry; early 20th-century educational iconography.",
    },
    {
        "name": "Sapphire Blue",
        "hex": "#0F52BA",
        "pantone": "7686 C",
        "nature": "Star sapphire gemstone; Blue Dacnis bird plumage; deep tropical reef waters.",
        "art": "Fabergé imperial eggs; Byzantine enamel; Renaissance Madonna robes.",
    },
    {
        "name": "Blue Grotto",
        "hex": "#004F98",
        "pantone": "7687 C",
        "nature": "Capri's Blue Grotto sea cave light; sunlight refracted through deep water; lapis mineral.",
        "art": "Romantic travel paintings of the Bay of Naples; Turner's Italian watercolors.",
    },
    {
        "name": "Brandeis Blue",
        "hex": "#0070FF",
        "pantone": "2727 C",
        "nature": "Intense summer sky at zenith; blue morpho butterfly at rest; electric eel bioluminescence.",
        "art": "Digital illustration; graphic design; Brandeis University institutional identity.",
    },
    {
        "name": "Blue Lagoon",
        "hex": "#ACE5EE",
        "pantone": "297 C",
        "nature": "Geothermal lagoons in Iceland; tropical atoll lagoons; glacial runoff over white sand.",
        "art": "Romantic landscape paintings; fashion photography; travel poster art of the mid-20th century.",
    },
    {
        "name": "Woad Blue",
        "hex": "#2C50A0",
        "pantone": "7685 C",
        "nature": "The woad plant (Isatis tinctoria) dye; ancient Celtic body paint source; deep lake water.",
        "art": "Medieval European textile dyeing before indigo trade; manuscript illuminations of the British Isles.",
    },
    {
        "name": "Cerulean Blue",
        "hex": "#2A52BE",
        "pantone": "2727 C",
        "nature": "Clear open ocean; Blue Jay wing; glacial lake in bright sunlight; cobalt mineral.",
        "art": "Picasso's Blue Period; Cézanne's Mont Sainte-Victoire backgrounds; Impressionist sky palettes.",
    },
    {
        "name": "Pale Blue",
        "hex": "#AFEEEE",
        "pantone": "291 C",
        "nature": "Thin cirrus cloud sky; Arctic ice surface in diffuse light; blue butterfly wing edge.",
        "art": "Watercolor washes in English landscape tradition; Japanese sumi-e sky; pale Rococo backgrounds.",
    },
    {
        "name": "Space Cadet",
        "hex": "#1D2951",
        "pantone": "533 C",
        "nature": "Night sky in clear mountain air; deep ocean at great depth; squid ink.",
        "art": "Vintage NASA space program posters; science fiction illustration; Mark Rothko's dark field paintings.",
    },
    {
        "name": "Peacock Blue",
        "hex": "#33A1C9",
        "pantone": "7711 C",
        "nature": "Peacock feather 'eye' center; tropical reef water; Blue-crowned Motmot breast feathers.",
        "art": "Art Nouveau and Art Deco jewelry; Tiffany stained glass; Mucha's jewel-toned backgrounds.",
    },
    {
        "name": "Bleu de France",
        "hex": "#318CE7",
        "pantone": "2727 C",
        "nature": "Provençal sky; Mediterranean at midday; blue iris (Iris germanica).",
        "art": "French royal heraldry (Fleur-de-lis on azure field); Gothic cathedral stained glass.",
    },
    {
        "name": "Maya Blue",
        "hex": "#73C2FB",
        "pantone": "292 C",
        "nature": "Caribbean Sea at noon; blue agave under direct sun; turquoise mineral deposits.",
        "art": "Mesoamerican Maya murals and ceramics (unique pigment made from indigo + palygorskite clay).",
    },
    {
        "name": "Nile Blue",
        "hex": "#19597D",
        "pantone": "7700 C",
        "nature": "The Nile River at dawn; faience glazed ceramic mineral; lapis veins in sandstone.",
        "art": "Egyptian faience objects; ancient Nile delta art; archaeological watercolor reconstructions.",
    },
    {
        "name": "Livid Blue",
        "hex": "#6699CC",
        "pantone": "7543 C",
        "nature": "Bruised skin; overcast winter sky; weathered slate; fog-shrouded fjords.",
        "art": "Norwegian landscape painting; Munch's brooding backgrounds; cold-key medical illustration.",
    },
    {
        "name": "Denim",
        "hex": "#1560BD",
        "pantone": "7684 C",
        "nature": "Indigo dye from Indigofera plant; fresh blueberries; deep river estuary.",
        "art": "Warhol's pop art Americana; 20th-century photographic portraiture; Levi's advertising campaigns.",
    },
    {
        "name": "Ice Blue",
        "hex": "#D6ECEF",
        "pantone": "9423 C",
        "nature": "Arctic ice surface in diffuse light; frozen lake edge; frost on glass; Antarctic snow.",
        "art": "Scandinavian design; Zaha Hadid's architectural renderings; crystal glassware design.",
    },
]


# ─────────────────────────────────────────────────────────────────────────────
#  UTILITY FUNCTIONS
# ─────────────────────────────────────────────────────────────────────────────

def hex_to_rgb(hex_color: str) -> tuple[int, int, int]:
    """Convert hex color string to (R, G, B) tuple."""
    hex_color = hex_color.lstrip("#")
    return tuple(int(hex_color[i:i+2], 16) for i in (0, 2, 4))


def color_distance(hex1: str, hex2: str) -> float:
    """Calculate Euclidean distance between two hex colors in RGB space."""
    r1, g1, b1 = hex_to_rgb(hex1)
    r2, g2, b2 = hex_to_rgb(hex2)
    return math.sqrt((r1 - r2) ** 2 + (g1 - g2) ** 2 + (b1 - b2) ** 2)


def ansi_color_block(hex_color: str, text: str = "  ") -> str:
    """Return a string that displays as a colored block in the terminal."""
    r, g, b = hex_to_rgb(hex_color)
    return f"\033[48;2;{r};{g};{b}m{text}\033[0m"


def brightness(hex_color: str) -> float:
    r, g, b = hex_to_rgb(hex_color)
    return 0.299 * r + 0.587 * g + 0.114 * b


def print_shade(shade: dict, index: int = None) -> None:
    """Pretty-print a single blue shade entry."""
    prefix = f"[{index}] " if index is not None else ""
    block = ansi_color_block(shade["hex"], "     ")
    label_color = "\033[38;2;30;30;30m" if brightness(shade["hex"]) > 128 else "\033[38;2;230;230;230m"

    print(f"\n{'─' * 60}")
    print(f"{prefix}\033[1m{shade['name']}\033[0m")
    print(f"  Hex     : {shade['hex']}")
    print(f"  Pantone : {shade['pantone']}")
    print(f"  Swatch  : {block}")
    print(f"  Nature  : {shade['nature']}")
    print(f"  Art     : {shade['art']}")


def search_by_name(query: str) -> list[dict]:
    query = query.lower()
    return [s for s in BLUE_SHADES if query in s["name"].lower()]


def search_by_pantone(query: str) -> list[dict]:
    query = query.lower()
    return [s for s in BLUE_SHADES if query in s["pantone"].lower()]


def find_closest(hex_color: str) -> dict:
    """Find the named blue shade closest to the given hex color."""
    return min(BLUE_SHADES, key=lambda s: color_distance(hex_color, s["hex"]))


def export_csv(filepath: str) -> None:
    fields = ["name", "hex", "pantone", "nature", "art"]
    with open(filepath, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=fields)
        writer.writeheader()
        writer.writerows(BLUE_SHADES)
    print(f"✅ Exported {len(BLUE_SHADES)} blue shades to '{filepath}'")


# ─────────────────────────────────────────────────────────────────────────────
#  MAIN / CLI
# ─────────────────────────────────────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(
        description="🔵 Blue Shades Encyclopedia — named blues with Pantone, nature & art references."
    )
    parser.add_argument("--name",    type=str, help="Search for a blue by name substring")
    parser.add_argument("--pantone", type=str, help="Search by Pantone number (e.g. '287 C')")
    parser.add_argument("--hex",     type=str, help="Find the closest named blue to a hex code (e.g. #0047AB)")
    parser.add_argument("--export",  type=str, help="Export all shades to a CSV file (provide filename)")
    parser.add_argument("--all",     action="store_true", help="Show all blue shades (default if no args)")

    args = parser.parse_args()

    print("\n\033[1m╔══════════════════════════════════════════╗\033[0m")
    print(  "\033[1m║      🔵  BLUE SHADES ENCYCLOPEDIA  🔵    ║\033[0m")
    print(  "\033[1m╚══════════════════════════════════════════╝\033[0m")
    print(f"  Database contains {len(BLUE_SHADES)} named shades of blue.\n")

    if args.export:
        export_csv(args.export)
        return

    if args.hex:
        closest = find_closest(args.hex)
        print(f"  Closest named blue to \033[1m{args.hex}\033[0m:")
        print_shade(closest)
        return

    if args.name:
        results = search_by_name(args.name)
        if results:
            print(f"  Results for name search '\033[1m{args.name}\033[0m' ({len(results)} found):")
            for i, shade in enumerate(results, 1):
                print_shade(shade, index=i)
        else:
            print(f"  No results found for name: '{args.name}'")
        return

    if args.pantone:
        results = search_by_pantone(args.pantone)
        if results:
            print(f"  Results for Pantone search '\033[1m{args.pantone}\033[0m' ({len(results)} found):")
            for i, shade in enumerate(results, 1):
                print_shade(shade, index=i)
        else:
            print(f"  No results found for Pantone: '{args.pantone}'")
        return

    # Default: show all
    print(f"  Showing all {len(BLUE_SHADES)} named shades:\n")
    for i, shade in enumerate(BLUE_SHADES, 1):
        print_shade(shade, index=i)

    print(f"\n{'─' * 60}")
    print(f"  Total: {len(BLUE_SHADES)} blue shades displayed.")
    print("  Tip: Use --name, --pantone, --hex, or --export for filtering.\n")


if __name__ == "__main__":
    main()
