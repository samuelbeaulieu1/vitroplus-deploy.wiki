--
-- SYNC;
--

--
-- SYNC FOR EMPLOYEE TABLE;
--

DELETE FROM vp_employee;

INSERT INTO vp_employee (id, created_at, firstname, lastname, pin, branch_id, is_constant_hours, constant_hours, email) (SELECT id,created_at,prenom as firstname,nom as lastname,pin,succursale_id as branch_id,constant_hours as is_constant_hours,hours as constant_hours,courriel as email FROM vp_employe2);

--
-- END SYNC FOR EMPLOYEE TABLE;
--

--
-- SYNC FOR BRANCH TABLE;
--

DELETE FROM vp_branch;

INSERT INTO vp_branch (id, created_at, store, owner, address, phone) (SELECT id,created_at,magasin as store,proprietaire as owner, adresse as address, telephone as phone FROM vp_succursale2);

--
-- END SYNC FOR BRANCH TABLE;
--

--
-- SYNC FOR CLOCK TABLE;
--

DELETE FROM vp_clock;

INSERT INTO vp_clock (id, created_at, employee_id, date) (SELECT id, created_at, employe_id as employee_id, date FROM vp_clock2);

--
-- END SYNC FOR CLOCK TABLE;
--

--
-- END SYNC;
--