# 🌍 xclimi

**xclimi** is an open-source organization dedicated to defining and implementing **GCMI (General Circulation Model Interface)** — a minimal, WSGI-style interface for climate modeling.

The goal of GCMI is to:

* Provide a clear and minimal function signature set (`init_fn / step_fn / run_fn`) to abstract the core of climate models.
* Stay backend-neutral by aligning with the **Array API**, supporting NumPy, JAX, PyTorch, and beyond.
* Use **middleware** and **hooks** to modularize numerical stabilization, physical consistency, energy/water budget checks, and diagnostics.
* Ensure cross-implementation reproducibility through **gcmi-test**, a pure data–driven compliance test suite.

---

## Project Structure

* **[gcmi-spec](https://github.com/xclimi/gcmi-spec)**
  The protocol documents and version specifications.

* **[gcmi-test](https://github.com/xclimi/gcmi-test)**
  Data-driven compliance tests (fixtures, cases, oracles), a language-agnostic testing base.

* **[py-gcmi](https://github.com/xclimi/py-gcmi)**
  The Python reference implementation, with core APIs, middleware, hooks, and examples.

---

## Naming

* **GCMI**: the formal name of the protocol (*General Circulation Model Interface*), used in papers, specifications, and academic contexts.
* **xclimi**: the organization and ecosystem name, standing for *cross-climate modeling interface*. It emphasizes openness, cross-platform, and cross-language collaboration.
