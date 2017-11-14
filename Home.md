$db = new mysql('localhost','root','3306','database');

Usage habituel :

$req = $db->select('id,libelle,ref_type,forme') ->from('matable') ->ijoin('types','types.id = matable.ref_type') ->where('type = '2'') ->order('libelle') ->limit(10) ->get();

Usage maintenant possible :

$req = $db->select('id,libelle,ref_type,forme') ->from('matable') ->order('libelle');

$req->where('type = '2'');

if($pasTropDeResultat) { $req->limit(10); }

if($etMaJointure) { $req = makeJoin($req); }

$req->get();

function makeJoin($req) { $req->ijoin('types','types.id = matable.ref_type'); }
