### Diagrama
<img width="3200" height="1000" alt="Bridge" src="https://github.com/user-attachments/assets/ee1e4b03-4b7d-4ffa-a3a2-dded914e07f9" />

### Respuesta
Se debe crear la clase EDIExporter que implemente la interfaz ExportFormat. No requiere modificar Voucher ni sus subclases porque la abstracción depende de la interfaz mediante composición (inyección de dependencias), permitiendo agregar nuevos formatos concretos sin alterar el código existente.

### Ejecución
<img width="530" height="960" alt="image" src="https://github.com/user-attachments/assets/57e7e2ed-21bf-4a68-9e3c-3386110753d9" />

