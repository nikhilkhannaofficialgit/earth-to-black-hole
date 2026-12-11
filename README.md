# Earth to Black Hole

The portfolio of Nikhil Khanna, software engineer building LLM agent systems, told as a flight from Bengaluru to Sagittarius A\*.

Scroll, and the page flies with real physics up through the atmosphere, past the Moon, the Sun and the planets, out of the Solar System and into the black hole at the centre of the Milky Way.

**Live:** https://nikhilkhannaofficialgit.github.io/earth-to-black-hole/

[![The ship at 8 Schwarzschild radii from Sagittarius A*, with the lensed accretion disk arching over the shadow](docs/event-horizon.jpg)](https://nikhilkhannaofficialgit.github.io/earth-to-black-hole/#stage-19)

[![The launch site at 920 m, with altitude, outside air and mission clock on the HUD](docs/launch.jpg)](https://nikhilkhannaofficialgit.github.io/earth-to-black-hole/#stage-1)

Jump to any waypoint with `#stage-1` to `#stage-20` at the end of the URL.

One HTML file, raw WebGL2, no framework and no build step. Every frame is ray-marched in a single fragment shader.

## The route

| Stage | What you see | What is computed |
|---|---|---|
| Launch site → 408 km | Troposphere, stratosphere, Kármán line, ISS orbit | Rayleigh, Mie and ozone single scattering with Earth's shadow; US Standard Atmosphere 1976 for temperature and pressure |
| Moon, Sun, planets | Earthrise, Parker Solar Probe distance, Mars, Jupiter, Saturn's rings, Neptune | True radii and distances; Sun position for the launch date; Saturn's ring boundaries (C, B, Cassini Division, A, Encke gap, F) with shadows both ways |
| Heliopause → nearest stars | Voyager 1's crossing, Proxima and Alpha Centauri | Real sky from ESA Gaia, placed with J2000 galactic coordinates |
| Galaxy | Spiral arms from above, then the core | Volumetric model: thin and thick disks, log-spiral arms, 27° bar, bulge, dust that reddens light |
| Sgr A\* | Accretion disk, photon ring, event horizon | Schwarzschild geodesics per pixel; Doppler beaming and gravitational redshift on the disk |

## The flight computer

- After orbit, a constant 1 g burn with a flip at the midpoint. Speed, Lorentz factor, ship clock and Earth clock come from relativistic kinematics.
- The HUD shows altitude, outside air, radio delay to Earth, local gravity from every body, and the tidal stretch near the hole.
- Brackets mark real objects: planets, Voyager 1, Proxima Centauri, Andromeda, the Large Magellanic Cloud.
- Scroll back from the end and the ship falls in, collapses and rebuilds on the launch pad.

## Engineering notes

- **Precision:** positions span 10 orders of magnitude, from metres to 26,000 light-years. All geometry is float64 on the CPU; the GPU only receives camera-relative directions and distances.
- **Sharpness:** renders at native device pixels. When the GPU is slow, it cuts ray steps before it lowers resolution.
- **Textures:** 4K maps load first, then the 8K set streams in on capable GPUs. Mip levels are computed analytically, so branches in the shader don't blur.
- **Honest shortcuts:** planets are placed along the route, not where they are on the launch date. Light aberration is capped near light speed, because the real sky would shrink to a point ahead. The corona and the accretion disk are brightened so they can be seen.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Browsers block WebGL textures when the page is opened straight from disk, so use the server.

## Credits

- Earth: NASA Blue Marble and Black Marble (public domain)
- Mars: NASA Viking MDIM 2.1 (public domain)
- Moon, Jupiter, Saturn: [Solar System Scope](https://www.solarsystemscope.com/textures/), based on NASA data, CC BY 4.0
- Sky: "The colour of the sky from Gaia's Early Data Release 3", ESA/Gaia/DPAC, CC BY-SA 3.0 IGO, reprojected to equirectangular

Code © 2026 Nikhil Khanna. Images remain under the licences above.
