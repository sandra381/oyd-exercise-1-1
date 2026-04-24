# Exercise 1.1 — What Will Terraform Do?

- **Course:** Optimizaciones y Desempeño — Cloud Deployment Automation  
- **Session:** 1 — April 23, 2026  
- **Students:** Gabriela Navarro y Sandra Soria
---

## Task 1 — Initialize and Validate

**Output de `terraform validate`:**

```
PS C:\Users\danie\OneDrive\Escritorio\oyd-exercise-1-1> terraform validate
Success! The configuration is valid.
```
---
# Task 2 — Read the plan
                                                                                                                                                    
```
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_s3_bucket.exercise will be created
  + resource "aws_s3_bucket" "exercise" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = "oyd-exercise-bucket-2026"
      + bucket_domain_name          = (known after apply)
      + bucket_prefix               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = false
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = (known after apply)
      + request_payer               = (known after apply)
      + tags                        = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
        }
      + tags_all                    = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }
```
**1. How many resources will be created, changed, or destroyed?**

Se creará **1** recurso (`aws_s3_bucket.exercise`), se cambiarán **0** y se destruirán **0**. Terraform solo necesita crear el bucket desde cero, ya que no existe ningún estado previo ni infraestructura desplegada anteriormente.

**2. What does the `+` symbol next to each attribute mean?**

El símbolo `+` indica que ese atributo será creado por primera vez. Como el recurso aún no existe en AWS, todos sus atributos son nuevos. Terraform lo usa para comunicarle al usuario que ese valor será añadido cuando se ejecute terraform apply.

**3. Find one attribute marked as `(known after apply)`. Why can't Terraform know that value before apply?**

El atributo `id` está marcado como `(known after apply)`. Terraform no puede conocer este valor de antemano porque AWS lo genera automáticamente al momento de crear el recurso, ya que depende del ID de la cuenta y de la región donde se despliega. Antes de que el recurso exista físicamente en AWS, ese valor simplemente no existe.

---

# Task 3 — Predict a change
```
  # aws_s3_bucket.exercise will be created
  + resource "aws_s3_bucket" "exercise" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = "oyd-exercise-bucket-2026"
      + bucket_domain_name          = (known after apply)
      + bucket_prefix               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = false
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = (known after apply)
      + request_payer               = (known after apply)
      + tags                        = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
          + "Owner"       = "Gabriela Navarro y Sandra Soria"
        }
      + tags_all                    = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
          + "Owner"       = "Gabriela Navarro y Sandra Soria"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }
```

**1. Did Terraform propose to destroy and recreate the bucket, or update it in place?**

Terraform propuso actualizar el recurso en su lugar. Al agregar el tag `Owner`, Terraform detectó que solo necesita modificar los metadatos del bucket, sin necesidad de destruirlo ni recrearlo.

**2. Why does that distinction matter?**

Esta distinción es muy importante en entornos reales. Si Terraform destruyera y recreara el bucket cada vez que se hace un cambio menor, todos los datos almacenados en él se perderían permanentemente. Una actualización en su lugar modifica únicamente el atributo necesario sin afectar el contenido del recurso. En producción, una destrucción accidental puede tener consecuencias graves e irreversibles.

---

# Task 4 — State reasoning
**1. What does the absence (or presence) of the state file tell you about the relationship between plan and state?**

La ausencia del archivo `.tfstate` confirma que `terraform plan` no genera ni modifica el estado. El archivo de estado solo se crea cuando se ejecuta `terraform apply`, que es cuando Terraform realmente despliega los recursos en la nube. Esto demuestra que `plan` es una operación de solo lectura: analiza la configuración, muestra qué cambios se harían, pero no ejecuta nada. El estado únicamente refleja la infraestructura real que ya fue desplegada, no lo que está planeado.
