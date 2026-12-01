# Los prompts con los que Claude hizo este video con una vista previa en 3D

Página regalo del CTA **ESTRATEGIA** (@soydiegoosorio, reel «Lo más difícil con IA: la cámara»): Claude arma la vista
previa en 3D (previz) en Blender y MAGI-2 de Higgsfield la vuelve cine con la misma cámara. Una página por video.

Página: https://diegodoc1111.github.io/previz-con-claude/

## Fuentes verificadas
- MAGI-2 (`magi_2`) en Higgsfield: solo 1080p, 2,5 créditos por segundo (`higgsfield generate cost magi_2 --prompt test
  --duration 5 --resolution 1080p` = 12,5 créditos, consultado el 1-dic-2026); acepta video de referencia (`--video`) e
  imágenes de referencia (`--image-references`).
- Costo del video: las 3 tomas que salen en el reel = 37,5 créditos = 0,48 USD con el plan de 115 USD por 9.000 créditos
  (se generó una cuarta, al volante, que no se usó).
- Los pedidos de MAGI-2 son los del archivo `genera.sh` del reel, sin cambios.
- Blender, gratis y de código abierto: https://www.blender.org/download/
- Conector MCP de Higgsfield (`https://mcp.higgsfield.ai/mcp`): centro de ayuda de Higgsfield,
  https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-claude
- Comandos de instalación de Claude Code: https://code.claude.com/docs/en/setup
