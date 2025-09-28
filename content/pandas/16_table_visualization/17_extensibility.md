# Extensibility

Extend Styler by writing helper functions, registering custom templates, or integrating with dashboards.

- Build wrapper functions around `.style` to encapsulate house styles.
- Register custom Jinja2 templates via `Styler.set_table_styles`.
- Feed `styler.to_html()` into Dash/Streamlit components for interactive scorecards.
