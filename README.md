# Student records security

**T-SQL · Python · pyodbc**

Compare how five roles access grades, attendance and profile data.

## Local lab

The [SQL script](Project_SQL.sql) defines encrypted fields, clearance checks and stored procedures. [The portal](app.py) maps each action to a procedure and checks role and input constraints. The lab uses locally configured demo accounts and a trusted local certificate. Keep it on a disposable development instance.

1. Install SQL Server Express, Microsoft ODBC Driver 17 or 18, Python 3 and pyodbc with **python -m pip install -r requirements.txt**.
2. In SSMS enable SQLCMD mode. In an unsaved copy, prepend SQLCMD variable definitions using **:setvar NAME "value"**. Set **SRMS_MASTER** and **LAB_PASSWORD_1** through **LAB_PASSWORD_7** to distinct strong local values. Set **DEMO_EMAIL_1** through **DEMO_EMAIL_6** to distinct fictional email addresses. Avoid quotes and SQLCMD substitution characters in values. Never commit the configured script. Run as an administrator on a fresh instance. The script stops if SRMS already exists.
3. For guest access set the environment variable **LAB_PASSWORD_7** to the same value used in SQLCMD. Run **python app.py** with Windows authentication. Set SRMS_SERVER to override the default local SQLEXPRESS instance. The portal opens on loopback.
4. Sign in as **student1** with **LAB_PASSWORD_4** to inspect published grades. Compare with **admin** using **LAB_PASSWORD_1** for role requests.

Part 12 exercises read restrictions, blocked writes and changes rolled back after testing. Review the SQL results before using the portal.
