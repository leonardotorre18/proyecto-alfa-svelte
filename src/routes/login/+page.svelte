<!DOCTYPE html>

<html class="light" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@200;300;400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    "colors": {
                        "inverse-surface": "#0b0f10",
                        "background": "#f7f9fb",
                        "surface-container-lowest": "#ffffff",
                        "on-secondary": "#f7f9ff",
                        "surface-bright": "#f7f9fb",
                        "on-primary-fixed": "#1d3989",
                        "outline-variant": "#a9b4b9",
                        "on-tertiary-fixed-variant": "#4a596c",
                        "tertiary": "#526073",
                        "on-tertiary": "#f7f9ff",
                        "on-secondary-container": "#435368",
                        "surface": "#f7f9fb",
                        "on-error": "#fff7f7",
                        "on-primary-fixed-variant": "#3d57a7",
                        "on-tertiary-fixed": "#2e3d4e",
                        "primary-dim": "#334d9d",
                        "tertiary-fixed-dim": "#c1d0e6",
                        "tertiary-fixed": "#cfdef5",
                        "primary-fixed-dim": "#c9d3ff",
                        "on-surface-variant": "#566166",
                        "inverse-on-surface": "#9a9d9f",
                        "secondary-dim": "#44546a",
                        "on-surface": "#2a3439",
                        "inverse-primary": "#8fa7fe",
                        "surface-variant": "#d9e4ea",
                        "surface-container-low": "#f0f4f7",
                        "primary-fixed": "#dce1ff",
                        "secondary-container": "#d3e4fe",
                        "tertiary-container": "#cfdef5",
                        "error-container": "#ff8b9a",
                        "primary": "#4059aa",
                        "surface-container": "#e8eff3",
                        "surface-dim": "#cfdce3",
                        "surface-container-highest": "#d9e4ea",
                        "secondary-fixed": "#d3e4fe",
                        "on-tertiary-container": "#414f62",
                        "error-dim": "#4f0116",
                        "secondary-fixed-dim": "#c5d6f0",
                        "surface-container-high": "#e1e9ee",
                        "on-primary": "#f8f7ff",
                        "surface-tint": "#4059aa",
                        "primary-container": "#dce1ff",
                        "on-error-container": "#782232",
                        "tertiary-dim": "#465467",
                        "on-secondary-fixed-variant": "#4d5d73",
                        "on-background": "#2a3439",
                        "outline": "#717c82",
                        "on-primary-container": "#334c9d",
                        "secondary": "#506076",
                        "on-secondary-fixed": "#314055",
                        "error": "#9e3f4e"
                    },
                    "borderRadius": {
                        "DEFAULT": "0.125rem",
                        "lg": "0.25rem",
                        "xl": "0.5rem",
                        "full": "0.75rem"
                    },
                    "fontFamily": {
                        "headline": ["Manrope"],
                        "display": ["Manrope"],
                        "body": ["Manrope"],
                        "label": ["Manrope"]
                    }
                },
            },
        }
    </script>
<style>
        body {
            font-family: 'Manrope', sans-serif;
            -webkit-font-smoothing: antialiased;
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .ghost-border-focus:focus-within {
            outline: 1px solid rgba(64, 89, 170, 0.15);
        }
    </style>
</head>
<body class="bg-background text-on-surface min-h-screen flex flex-col items-center justify-center p-6 md:p-12 overflow-x-hidden">
<!-- The Shell Mandate: Transactional pages (Login) suppress the global navigation and footer to focus on the canvas. -->
<main class="w-full max-w-[1440px] flex flex-col items-center justify-center relative">
<!-- Background Architectural Accent -->
<div class="absolute -top-40 -left-40 w-[600px] h-[600px] bg-primary-fixed-dim opacity-20 blur-[120px] rounded-full pointer-events-none"></div>
<div class="absolute -bottom-40 -right-40 w-[500px] h-[500px] bg-secondary-container opacity-10 blur-[100px] rounded-full pointer-events-none"></div>
<!-- Branding Anchor -->
<div class="mb-12 text-center">
<h1 class="text-on-surface font-display text-xl font-bold tracking-[-0.02em] uppercase mb-1">
                ETHEREAL MONOLITH
            </h1>
<div class="w-8 h-[2px] bg-primary mx-auto"></div>
</div>
<!-- Login Canvas: The Central Architected Space -->
<div class="w-full max-w-md bg-surface-container-lowest p-10 md:p-16 rounded-xl shadow-[0_12px_40px_rgba(30,58,138,0.06)] relative z-10">
<header class="mb-10">
<h2 class="font-display text-3xl font-bold tracking-tight text-on-surface mb-2">
                    Welcome back.
                </h2>
<p class="text-on-surface-variant font-body text-lg leading-relaxed">
                    Enter your details to access the studio archive.
                </p>
</header>
<form class="space-y-8">
<!-- Input Group: Email -->
<div class="space-y-2 group">
<label class="block font-label text-xs uppercase tracking-widest text-on-surface-variant font-semibold" for="email">
                        Email Address
                    </label>
<div class="relative ghost-border-focus rounded-lg transition-all duration-300">
<input class="w-full px-0 py-3 bg-transparent border-t-0 border-x-0 border-b-2 border-surface-container-highest focus:border-primary focus:ring-0 text-on-surface font-body text-lg placeholder:text-outline-variant/40 transition-colors" id="email" placeholder="architect@ethereal.com" type="email"/>
</div>
</div>
<!-- Input Group: Password -->
<div class="space-y-2 group">
<div class="flex justify-between items-center">
<label class="block font-label text-xs uppercase tracking-widest text-on-surface-variant font-semibold" for="password">
                            Password
                        </label>
<a class="text-xs font-label uppercase tracking-widest text-primary font-bold hover:text-primary-dim transition-colors" href="#">
                            Forgot?
                        </a>
</div>
<div class="relative ghost-border-focus rounded-lg transition-all duration-300">
<input class="w-full px-0 py-3 bg-transparent border-t-0 border-x-0 border-b-2 border-surface-container-highest focus:border-primary focus:ring-0 text-on-surface font-body text-lg placeholder:text-outline-variant/40 transition-colors" id="password" placeholder="••••••••" type="password"/>
</div>
</div>
<!-- Primary Action -->
<div class="pt-4">
<button class="w-full py-5 bg-primary hover:bg-primary-dim text-on-primary font-label font-bold uppercase tracking-widest text-sm rounded-md transition-all duration-300 transform active:scale-[0.98] shadow-lg shadow-primary/10" type="submit">
                        Enter Archive
                    </button>
</div>
</form>
<!-- Secondary Path -->
<footer class="mt-12 text-center">
<p class="text-on-surface-variant font-body text-sm">
                    New to the monolith? 
                    <a class="text-primary font-bold ml-1 hover:underline underline-offset-4 decoration-1" href="#">
                        Create an account
                    </a>
</p>
</footer>
</div>
<!-- Decorative Image Element: Ethereal Composition -->
<div class="mt-20 w-full max-w-4xl grid grid-cols-1 md:grid-cols-3 gap-6 opacity-60">
<div class="h-40 bg-surface-container-high rounded-xl overflow-hidden relative group cursor-pointer">
<img class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-700" data-alt="A minimalist architectural shot of a high-end art gallery interior with soft blue ambient lighting and vast white walls. The composition features sharp geometric shadows and a serene, ethereal atmosphere that emphasizes clean lines and negative space. The lighting is diffused and modern, creating a quiet and contemplative mood." src="https://lh3.googleusercontent.com/aida-public/AB6AXuB1256mPVDOZ2HjB4Fo4wzbxnv-8t5k7PCbNgwF9PBsNHlZCyNBLj0inHSimdthzGpuBAA60dp5sFuGCGI2eVYS1b-BY9ldpKWoCrNh3g-2lSEDyVwVQEa3sjqNSgsMek7Gsq6HZXqkl0S-x13xj-Ymnm2HURMxF_4CWCmbJyeZbQYzSEb_pIQvVVBuZ1jqmGQlexVFVFMcykosvMNQJS4qMA040jhGJL4jo6b9b-aQ7Pgs8lcHYQsz4tOA6zQcMHL73Fe7PB7gTqc"/>
<div class="absolute inset-0 bg-primary/10 mix-blend-multiply transition-opacity group-hover:opacity-0"></div>
</div>
<div class="h-40 bg-surface-container-high rounded-xl overflow-hidden relative group cursor-pointer md:translate-y-6">
<img class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-700" data-alt="A macro detail shot of textured off-white architectural concrete with subtle blue light hitting a sharp corner. The visual style is rooted in brutalist minimalism, focusing on the sophisticated interplay between light and dark tones of slate and navy. The image conveys a sense of permanence and structural elegance within a modern design framework." src="https://lh3.googleusercontent.com/aida-public/AB6AXuAcTFyMmxJAmIoHuKXImiGv6riAavKy8Xe-iCGWxrvolELup2itRDI-OB2aqIMVJg0LyPYt18VCwXxRmIzvoaMZI-_6u8xOWLNx7cNa0gV6mvOESQjkg9bRZA-lGH-VtPajZ-eBbYpeWPBg5DWj2UXfWr_F_O2xd0BhwuDPy_jcUE9MF4Eg0Bd-hJTqrDUYSbxN9q-cS7Z9zU7sVgBLSHevBpxsWgXYorT8oSlSHNhlLLlXOGj1ZwaryEjyeBbVl4P0oiB0D_liMNI"/>
<div class="absolute inset-0 bg-primary/10 mix-blend-multiply transition-opacity group-hover:opacity-0"></div>
</div>
<div class="h-40 bg-surface-container-high rounded-xl overflow-hidden relative group cursor-pointer">
<img class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-700" data-alt="A low angle view of a sleek glass skyscraper reflecting a clear, pale blue sky at twilight. The architectural lines are crisp and vertical, embodying the editorial minimalism of the design system. The color palette consists of cool blues and deep navy tones, evoking an authoritative yet calm technological atmosphere." src="https://lh3.googleusercontent.com/aida-public/AB6AXuB0kMzpLs8BklDedGGbcZot19u4J9aXFGGqdbIa9eM0Tw6VfMpMVfxBDwznOE19MSh2hZtT35vcrf1DlEpGprEEoxRI18-00KbM1ZosJWo823AQ1FeFmekbELPWX52I56DIFJCv9gB6sEU8Pft1d5zwuApiIh1pVOcZDHcfVHMzRBSlLMOAhhqwafai640CNHKC2bH54NZwUwiDSl7iN_Z_o_3Xm9HhsYj0mmCsRh2Tb0XXL3mfb9VZXqXFFaPjXQLVgE115OmkDwo"/>
<div class="absolute inset-0 bg-primary/10 mix-blend-multiply transition-opacity group-hover:opacity-0"></div>
</div>
</div>
</main>
<!-- Subtle Legal/Metadata Footer (Transactional Style) -->
<footer class="mt-auto py-8 w-full max-w-[1440px] px-12 flex justify-between items-center opacity-40">
<p class="font-label text-[10px] tracking-[0.2em] uppercase text-on-surface-variant">
            © 2024 ETHEREAL MONOLITH
        </p>
<div class="flex space-x-6">
<a class="font-label text-[10px] tracking-[0.2em] uppercase text-on-surface-variant hover:text-primary transition-colors" href="#">Security</a>
<a class="font-label text-[10px] tracking-[0.2em] uppercase text-on-surface-variant hover:text-primary transition-colors" href="#">Privacy</a>
</div>
</footer>
</body></html>